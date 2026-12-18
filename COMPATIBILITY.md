# dsh-md-studio — DSH compatibility

## v1.3.18 — DSH 0.3.0-rc.4

**Date**: 2026-12-18  
**Plugin Version**: 1.3.18  
**DSH Kernel**: 0.3.0-rc.4（`Runtime.getVersion`）  
**Declared Support**: `>=0.3.0-rc.4 <0.4.0-0`

`^0.2.2-rc.5` / `<0.3.0-0` 不包含任何 `0.3.0` 预发布版本，所以 1.3.17 在本内核上会被直接拒绝。1.3.18 把下限改成实测版本 `0.3.0-rc.4`。

对照本安装的升级指南（从离开 `0.2.2-rc.5` 到 `0.3.0-rc.4`）后，插件实际用到的面没有改调用方式：

- `sidebar.right.tab.document` 仍按 key `@deepseek-ai/dsh-client-ui-sidebar-documentpreview/markdown` 替换官方 Markdown 正文；正文仍收到 `{ kind: 'text', text, ... }`。
- `ctx.skills.registerProvider(factory)`、`ctx.systemPrompt.section({ name, order, text })`、`ctx.webServer.register({ kind, path, handler })` 与 0.3.0-rc.4 的服务契约一致。WebServer 路由默认 `auth: 'required'` 在 0.2.2-rc.5 已经生效，本次不改。
- 客户端运行在 React 19.3；本包只 `import 'react'` 且构建时 external，未使用已删除的 `ReactDOM.render` / `findDOMNode` 等 API。peer 改为 `react@^19.3.1`。

0.2.x 不再在 `engines.dsh` 中声明。下面的 0.2.2-rc.5 记录只保留为当时的验证，不表示 1.3.18 仍支持该内核。

## v1.3.14 — DSH 0.2.2-rc.5 Compatibility Verification

**Date**: 2026-11-21  
**Plugin Version**: 1.3.14  
**DSH Kernel**: 0.2.2-rc.5（实测安装版本，`dsh --version`）  
**Declared Support**: `>=0.2.2-rc.5 <0.3.0-0`

## Version Range Policy

本插件只声明**实际验证过的内核下限**：`0.2.2-rc.5`。

- ✅ 声明最低版本 = 实测验证版本，两者一致
- ❌ 不再声称支持 `0.2.0-rc.2` / `0.2.2-rc.3` / `0.2.2-rc.4` —— 这些版本从未验证，此前的下限声明夸大了兼容范围
- 更低的内核版本属于「未验证」，不承诺可用；如在这些版本上遇到问题，欢迎提 issue

## Version Range Validation

✅ **DSH 0.2.2-rc.5 is the declared and verified baseline**

- Minimum: 0.2.2-rc.5
- Verified: 0.2.2-rc.5
- Maximum: < 0.3.0-0

## Test Suite Results

**Environment**: DSH 0.2.2-rc.5, desktop profile, Windows

All test scenarios passed:

### Rendering Tests
- ✅ Mermaid diagram rendering (40 diagrams)
- ✅ SVG widget creation (5 widgets)
- ✅ Document preview (9 documents)
- ✅ Syntax auto-repair (4 repaired)
- ✅ HTML sanitization
- ✅ Invalid diagram isolation

### Chat Integration Tests
- ✅ Chat mermaid rendering
- ✅ Chat streaming stability
- ✅ Chat no-double-render
- ✅ Chat bare-svg widget
- ✅ Plain code untouched
- ✅ Chat theme rebuild
- ✅ Chat disposal

### UI Features
- ✅ Source toggle
- ✅ Fullscreen mode
- ✅ SVG download
- ✅ Dark theme rerender
- ✅ File switching
- ✅ Plugin disposal

### Documentation Rendering
- ✅ Doc mds-diagram widget
- ✅ Doc bare-svg widget

### v1.3.13+ Additions (re-verified on DSH 0.2.2-rc.5, 2026-11-21)
- ✅ SVG text contrast guard: 5 fixtures (group inheritance / no fill / white-on-pastel / white-on-dark kept / canvas text) all ≥4.5:1
- ✅ Runtime route security: same-origin 200, cross-site 403, path traversal 404, non-GET/HEAD 405, HEAD without body
- ✅ Diagram contrast checker `check-svg-contrast.mjs` self-test (bad fixtures rejected, palette fixtures accepted)

## Real GUI Validation (session-3822c978)

**Test Date**: 2026-11-19  
**DSH Version**: 0.2.2-rc.5

### SVG Architecture Diagrams
- ✅ DSH-AIOS dual-loop architecture (1120×800)
- ✅ Complete rendering with title, legend, controls
- ✅ Height auto-adapt without truncation
- ✅ Light/dark theme support

### Math Formula Rendering
- ✅ Inline formulas: $E=mc^2$, $a^2+b^2=c^2$
- ✅ Block formulas: quadratic formula, matrices, Maxwell equations
- ✅ Special delimiters: `\(...\)` and `\[...\]`
- ✅ False-positive prevention: $5, $10, $HOME not rendered as formulas

### Mermaid Diagrams
- ✅ Flowcharts, sequence diagrams
- ✅ Syntax auto-repair
- ✅ Widget controls (fit width, fullscreen, download)

## Breaking Changes Check

**No breaking changes detected** between DSH 0.2.2-rc.3 (development reference) and 0.2.2-rc.5 (verified baseline):

- Plugin activation mechanism: ✅ Compatible
- Client injection lifecycle: ✅ Compatible
- File preview slot: ✅ Compatible
- Chat message DOM structure: ✅ Compatible
- Theme variables: ✅ Compatible
- HMR (Hot Module Reload): ✅ Compatible

## Plugin Manager Status

```json
{
  "entryId": "include:md-studio",
  "moduleName": "dsh-md-studio",
  "enabled": true,
  "fiberPhase": "active"
}
```

## Conclusion

✅ **dsh-md-studio v1.3.14 is fully compatible with DSH 0.2.2-rc.5**

All features work as expected:
- File preview rendering
- Chat-side rendering
- Mermaid diagrams
- Hand-drawn SVG (mds-diagram)
- KaTeX math formulas
- GFM tables, syntax highlighting

No code changes required for rc.5 support.

## Upgrade Path

Users on DSH 0.2.2-rc.5 can safely install or upgrade to dsh-md-studio v1.3.14:

```bash
# Install
npm install -g dsh-md-studio@1.3.14

# Or via DSH plugin manager
dsh plugin add dsh-md-studio
```

After installation, **restart DSH completely** (not just refresh) to activate the plugin.

## Version Support Matrix

| DSH Version | dsh-md-studio 1.3.14 | Notes |
|-------------|----------------------|-------|
| 0.2.0-rc.2  | ❌ Not advertised | Never verified — previous lower bound claimed unverified support |
| 0.2.0-rc.3  | ❌ Not advertised | Never verified |
| 0.2.1       | ❌ Not advertised | Never verified |
| 0.2.2-rc.3  | ❌ Not advertised | Development reference only, not a verified baseline |
| 0.2.2-rc.4  | ❌ Not advertised | Never verified |
| 0.2.2-rc.5  | historical only | Verified for 1.3.14; 1.3.18 no longer declares 0.2.x |
| 0.3.0-rc.4  | declared | Lower bound of 1.3.18 (`>=0.3.0-rc.4 <0.4.0-0`) |
| 0.4.0+      | ❌ Not supported | Upper bound excludes the next major |

---

**Next Review**: When DSH 0.3.0 is released, re-validate compatibility and update engines declaration if needed.

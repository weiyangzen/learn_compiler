# Research: sources/bpf-next/lib/fonts/Kconfig

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/fonts/Kconfig`
- Purpose: Kconfig menu for built-in console font selection.
- Important symbols/config: top-level `FONT_SUPPORT` and `FONTS`, per-font booleans like `FONT_8x16`, `FONT_SUN8x16`, `FONT_TER16x32`, and `FONT_AUTOSELECT` which defaults to `FONT_8x16` when no explicit alternative is enabled.
- Dependencies/integration: selections are gated by console/display configs such as `FRAMEBUFFER_CONSOLE`, `DRM_PANIC`, `DRM_CLIENT_LOG`, `STI_CONSOLE`, `BOOTX_TEXT`, `EARLYFB`, and architecture symbols like `SPARC`.
- Risks/study notes: dependency/default logic is dense and can auto-enable a fallback font unexpectedly; several entries explicitly warn that not all drivers support them.

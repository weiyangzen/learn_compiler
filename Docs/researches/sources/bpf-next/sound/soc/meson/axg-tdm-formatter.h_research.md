# Research: sources/bpf-next/sound/soc/meson/axg-tdm-formatter.h

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-tdm-formatter.h`
- Purpose: Public interface for TDM formatter drivers.
- Important symbols/configuration: `struct axg_tdm_formatter_hw`, `struct axg_tdm_formatter_ops`, `struct axg_tdm_formatter_driver`, and exported helpers for mask programming, DAPM event handling, and platform probe.
- Dependencies/integration: Shared by TDM formatter implementations such as `axg-tdmin.c`.
- Risks/study notes: Small but important abstraction boundary: formatter implementations only provide stream discovery plus enable/disable/prepare hooks.

# Research: sources/bpf-next/drivers/pinctrl/vt8500/Kconfig

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/vt8500/Kconfig`
Purpose: Kconfig menu for VIA/Wondermedia WMT-family pinctrl drivers.

Important symbols/configuration: Internal `PINCTRL_WMT` selects `PINMUX` and `GENERIC_PINCONF`. SoC-specific bools are `PINCTRL_VT8500`, `PINCTRL_WM8505`, `PINCTRL_WM8650`, `PINCTRL_WM8750`, and `PINCTRL_WM8850`, all gated under `if ARCH_VT8500` and selecting `PINCTRL_WMT`. Architecture dependencies vary per SoC.

Dependencies/integration: Controls building of shared WMT code and each data-only SoC frontend.

Risks/study notes: These options are architecture-specific rather than `COMPILE_TEST`-friendly, so build coverage is narrower than in the Visconti case.

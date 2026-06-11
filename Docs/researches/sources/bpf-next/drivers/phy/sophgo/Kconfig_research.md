# Research: sources/bpf-next/drivers/phy/sophgo/Kconfig

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/sophgo/Kconfig`
- Purpose: enable Sophgo CV18XX/SG200X USB2 PHY support.
- Important symbols/config: `PHY_SOPHGO_CV1800_USB2`.
- Dependencies: `ARCH_SOPHGO || COMPILE_TEST`, `MFD_SYSCON`, `USB_SUPPORT`; selects `GENERIC_PHY`.
- Integration role: build gate for the single Sophgo PHY source.
- Risks/study notes: constrained to USB2/DWC2-style use per help text; no separate OTG feature gate.

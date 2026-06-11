# Research: sources/bpf-next/drivers/misc/c2port/Kconfig

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/c2port/Kconfig`
- Purpose: Kconfig entry point for Silicon Labs C2 programming support and the optional Duramar 2150 board-specific transport.
- Key symbols/config: `C2PORT` builds `c2port_core`; `C2PORT_DURAMAR_2150` depends on `X86` and enables the specific onboard microcontroller transport module.
- Dependencies/integration: board driver is only visible when the core menuconfig is enabled.
- Risks/study notes: help text makes the split explicit: core plus a client/transport module are both needed for actual hardware use.

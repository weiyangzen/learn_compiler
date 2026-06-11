# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-xaui.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-xaui.h`
- Purpose: helper API for XAUI interface probing, enablement, and link synchronization.
- Important symbols: extern `__cvmx_helper_xaui_probe`, `__cvmx_helper_xaui_enumerate`, `__cvmx_helper_xaui_enable`, `__cvmx_helper_xaui_link_get`, `__cvmx_helper_xaui_link_set`.
- Dependencies/integration: used by the generic helper dispatch when interface mode resolves to XAUI.
- Risks/study notes: same MAC-side contract as SGMII/SPI/RGMII; all real behavior is external to this header.

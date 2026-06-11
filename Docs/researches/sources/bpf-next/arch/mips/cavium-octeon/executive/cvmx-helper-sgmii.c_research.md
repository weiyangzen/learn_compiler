# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-sgmii.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-sgmii.c`
- Purpose: SGMII/1000BASE-X hardware bring-up and runtime link management.
- Important symbols: one-time init `__cvmx_helper_sgmii_hardware_init_one_time()` programs PCS timers and advertisements; `__cvmx_helper_sgmii_hardware_init_link()` resets PCS and waits for autoneg; `__cvmx_helper_sgmii_hardware_init_link_speed()` maps negotiated speed/duplex into PCS/GMX config; probe/enumerate/enable/link_get/link_set form the generic interface hooks.
- Dependencies/integration: depends on PCS/GMX CSR families, board-level link fallback for MAC mode, and generic helper setup/interrupt helpers.
- Risks: behavior diverges between 1000BASE-X, SGMII PHY mode, and SGMII MAC mode; many timeout paths simply fail link bring-up; simulator special-casing hides real autoneg flow.
- Study notes: probe force-enables `GMXX_INF_MODE.en` up front as an erratum workaround.

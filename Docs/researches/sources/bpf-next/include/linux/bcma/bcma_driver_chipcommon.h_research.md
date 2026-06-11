# Research: sources/bpf-next/include/linux/bcma/bcma_driver_chipcommon.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcma/bcma_driver_chipcommon.h`
- Purpose: register map, feature flags, per-core state structs, and helper APIs for the BCMA ChipCommon core and PMU.
- Important symbols: the large `BCMA_CC_*` register/bitfield namespace; `struct bcma_chipcommon_pmu`, optional flash descriptors (`bcma_pflash`, `bcma_sflash`, `bcma_nflash`), serial-port description, `struct bcma_drv_cc`, `struct bcma_drv_cc_b`, and helper macros/functions for register access, GPIO, watchdog, PLL, PMU, chipctl, and MII access.
- Dependencies: platform device, NAND platform data, GPIO framework, optional BCMA config symbols.
- Integration role: ChipCommon is the SoC housekeeping core: clocks, PMU, flash, GPIO, watchdog, OTP/SPROM, UARTs. BCMA bus setup and multiple child drivers depend on this header’s definitions.
- Risks: this is highly hardware-revision-specific. The register namespace mixes generic and chip-specific semantics, often annotated by core revision. Incorrect feature detection or register use across revisions would be dangerous. Optional embedded structs change with config and can affect consumers’ assumptions.
- Study notes: separate the concerns mentally: ChipCommon core registers, PMU registers, flash/NAND interfaces, GPIO/watchdog helpers, and chip-specific chipctl bits. The comments around rev constraints are essential.

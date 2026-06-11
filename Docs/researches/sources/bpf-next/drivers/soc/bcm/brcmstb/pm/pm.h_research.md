# Research: sources/bpf-next/drivers/soc/bcm/brcmstb/pm/pm.h

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/pm.h`
- Purpose: shared PM register offsets, bitfields, and cross-language declarations for Broadcom STB AON/PM support.
- Important symbols: AON register offsets (`AON_CTRL_PM_CTRL`, `AON_CTRL_PM_INITIATE`, etc.), PM bit masks (`PM_COLD_CONFIG`, `PM_WARM_CONFIG`, `PM_S2_COMMAND`, method-1 variants), and MIPS assembly prototypes.
- Dependencies/integration: consumed by both `pm-mips.c` and `s2-mips.S`/`s3-mips.S`; the `#ifndef CONFIG_MIPS` branch exposes a different ABI for non-MIPS builds.
- Risks: the header mixes generic PM definitions with MIPS-only ABI, so consumers need to respect `CONFIG_MIPS`; the trailing `#endif` before the include guard close is slightly terse but balanced.
- Study notes: `M1_PM_*` masks are defined here but not used in the visible MIPS path.

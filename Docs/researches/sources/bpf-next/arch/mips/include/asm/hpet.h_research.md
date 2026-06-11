# Research: sources/bpf-next/arch/mips/include/asm/hpet.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/hpet.h`
- Purpose: RS780-specific HPET register map and bringup constants.
- Important symbols/config: HPET register offsets/bitfields, MMIO address, fixed frequency/compare constants, and `setup_hpet_timer()` under `CONFIG_RS780_HPET`.
- Dependencies/integration/risk: platform-specific; hard-coded physical/MMIO addresses and IRQ routing deserve cross-check with board support.

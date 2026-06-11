# Research: sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_scd.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_scd.h`
- Purpose: BCM1480-specific System Control/Debug definitions: system configuration, watchdog reset routing, extended performance counters, address-trap agent encoding, and trace-control deltas.
- Important symbols: part IDs (`K_SYS_PART_*`), `M_/S_/V_/G_BCM1480_SYS_*` for `SCD_SYSTEM_CFG`, watchdog reset types (`K_BCM1480_SCD_WDOG_RESET_*`), `M_BCM1480_SPC_CFG_CLEAR/ENABLE`, address-trap agent IDs, and trace-mode fields.
- Dependencies: includes `sb1250_scd.h` and keeps the “what changed from 1250” model; uses `sb1250_defs.h` feature/bitfield helpers.
- Integration role: lets runtime probe chip type/pass and then program BCM1480-specific SCD behavior while still sharing common SB1250 code paths where possible.
- Risks/study notes: many BCM1480 symbols intentionally shadow SB1250 concepts with different layouts, so using generic `A_SCD_*`/`M_SPC_*` names on the wrong chip is dangerous; `M_BCM1480_SYS_RESERVED32` spans an unusually large mask and is worth double-checking against the manual.

# Research: sources/bpf-next/drivers/net/ethernet/renesas/rswitch.h

Source group: `group-002632-43f18eb6d292`
Grouped report: `Docs/researches/groups/group-002632-43f18eb6d292_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/rswitch.h`
- Purpose: shared register/descriptor/state header for the Renesas Ethernet Switch driver family.
- Important symbols: fixed topology constants (`RSWITCH_NUM_PORTS`, queue sizes, buffer sizing); extensive register map in `enum rswitch_reg`; mode/bitfield macros for ETHA, GWCA, COMA, MFWD, and interrupt blocks; descriptor formats `rswitch_desc`, `rswitch_ts_desc`, `rswitch_ext_desc`, `rswitch_ext_ts_desc`; driver state structs `rswitch_etha`, `rswitch_gwca_queue`, `rswitch_gwca`, `rswitch_device`, `rswitch_private`; helper prototypes `is_rdev()` and `rswitch_modify()`.
- Dependencies/configuration: includes PHY/platform support and depends on the standalone `rcar_gen4_ptp.h`. L2 and timestamp datapaths are encoded directly into descriptor and register macros.
- Integration role: this is the ABI anchor for both the main switch driver and the L2 offload helper; it defines how per-port netdevs, gateway queues, timestamps, and the shared PHC fit together.
- Risks/study notes: the header is heavily hardware-specific and encodes many hard limits (`3` ports, `128` queues, hardcoded GWCA assumptions). It also contains TODO comments about hardcoded ETHA/GWCA settings, which suggests ongoing bring-up rather than fully generalized support.

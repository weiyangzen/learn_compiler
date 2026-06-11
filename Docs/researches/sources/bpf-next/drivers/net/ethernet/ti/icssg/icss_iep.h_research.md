# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icss_iep.h

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icss_iep.h`
- Purpose: public ICSS IEP interface, register index enum, platform-data schema, clock-op callback contract, and driver-owned state structure.
- Important symbols: `struct icss_iep_plat_data`, `struct icss_iep`, and `struct icss_iep_clockops`; exported APIs cover acquisition, init/exit, raw counter reads, PHC index lookup, and firmware-only init.
- Configuration: register access is abstracted through `reg_offs[ICSS_IEP_MAX_REGS]` plus `flags`, allowing SoC-specific layouts without changing callers.
- Dependencies: mutex, regmap, PTP kernel API.
- Integration role: glue between ICSS IEP core and PRU Ethernet/firmware users.
- Risks: `struct icss_iep` mixes public-facing state and internal runtime flags; callers using callback ops must provide behavior consistent with the core’s PPS/perout/extts assumptions.
- Study notes: this header is the contract for both Linux-side PTP users and firmware-assisted clock backends.

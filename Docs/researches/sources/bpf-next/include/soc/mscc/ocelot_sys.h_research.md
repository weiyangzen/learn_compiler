# Research: sources/bpf-next/include/soc/mscc/ocelot_sys.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/mscc/ocelot_sys.h`
- Purpose: register fields for the SYS block, covering counters, pause handling, MAC flow control, timestamp extraction, and memory management state.
- Important symbols: `SYS_FRM_AGING_*`, `SYS_STAT_CFG_*`, `SYS_MAC_FC_CFG_*`, `SYS_PTP_STATUS_*`, `SYS_PTP_TXSTAMP_*`, `SYS_PTP_CFG_*`, and RAM init bits.
- Dependencies: implicit kernel bitfield macros.
- Integration role: common system-side support for statistics collection, pause/frame aging policy, and PTP TX timestamp FIFO handling.
- Risks: `SYS_PTP_*` encodings are part of a producer/consumer FIFO model; misuse can drop or misassociate timestamps. Counter view/clear programming is also easy to get wrong if shared concurrently.
- Study notes: the most integration-relevant pieces are the PTP status/next/txstamp registers and MAC flow-control configuration.

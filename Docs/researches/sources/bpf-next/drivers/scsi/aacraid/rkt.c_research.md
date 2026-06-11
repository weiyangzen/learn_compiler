# Research: sources/bpf-next/drivers/scsi/aacraid/rkt.c

Source group: `group-003171-4af219f359d2`
Grouped report: `Docs/researches/groups/group-003171-4af219f359d2_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/rkt.c`
- Purpose: Rocket/Drawbridge variant wrapper over RX transport, mainly to enforce a lower firmware command-capacity limit in message mode.
- Important symbols: `AAC_NUM_IO_FIB_RKT`, `aac_rkt_select_comm()`, `aac_rkt_ioremap()`, `aac_rkt_init()`.
- Dependencies: RX helpers `aac_rx_select_comm()` and `_aac_rx_init()`, plus `init->r7.max_io_commands` and host `can_queue` state.
- Integration role: specializes RX-family startup for Rocket controllers without duplicating the rest of the transport implementation.
- Risks: the comment admits the queue-limit correction can happen after FIB setup already occurred; it reduces future command issue depth but may not fully undo an earlier oversized configuration.
- Study notes: if researching queue sizing bugs, this file matters because it is the one place that force-clamps the negotiated command budget to `246 - AAC_NUM_MGT_FIB`.

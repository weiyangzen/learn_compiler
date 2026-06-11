# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_iq.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_iq.h`
- Purpose: defines LiquidIO host-side input queue abstractions, instruction formats, soft-command buffers, queue stats, and the public IQ API. “Input” is from device perspective; in host terms these queues are transmit/egress.
- Important symbols: `REQTYPE_*` classifies completion/freeing behavior; `struct octeon_instr_queue` holds queue state, DMA ring pointers, indices, doorbell registers, locks, thresholds, and stats; `struct octeon_soft_command` is the control/response object with DMA-backed request/response/context storage and completion state.
- Format/config: supports both 32-byte and 64-byte instruction layouts via `struct octeon_instr_32B` and `union octeon_instr_64B`; queue field `iqcmd_64B` selects format; `allow_soft_cmds` restricts soft commands to queues such as queue 0.
- Dependencies/integration: consumed by request/response managers, NIC data/control send paths, and mailbox/control flows; depends on `struct octeon_device`, queue config unions, kernel DMA, spinlocks, atomics, and completions.
- Risks: many semantics are encoded by raw bitfields and request types, so mismatched `reqtype`, queue selection, or instruction variant can corrupt completion handling; soft command lifetime relies on `caller_is_done`, callback, and response-manager coordination.
- Study notes: track the full path `octeon_prepare_soft_command()` -> `octeon_send_soft_command()` -> IQ request list -> ordered response list; `INCR_INSTRQUEUE_PKT_COUNT` is the main stats mutation helper used across the subsystem.

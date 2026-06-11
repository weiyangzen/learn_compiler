# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_droq.c

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_droq.c`
- Purpose: implementation of DROQ receive rings, including descriptor/buffer allocation, refill, packet harvesting, fast-path delivery, slow-path dispatch, and IRQ re-enable support.
- Important symbols: `octeon_droq_check_hw_for_pkts`, `octeon_init/delete_droq`, `octeon_droq_process_packets`, `octeon_droq_process_poll_pkts`, `octeon_droq_dispatch_pkt`, `octeon_droq_refill`, `octeon_retry_droq_refill`, `octeon_enable_irq`, `octeon_register/unregister_droq_ops`.
- Configuration/protocol: uses `opcode_slow_path()` to split firmware/control traffic from normal network data, `refill_threshold`/`pkts_per_intr` from config, and CN23xx credit/backpressure behavior via `pkts_credit_reg` checks.
- Dependencies: relies on `octeon_droq.h` ring types, `liquidio_common.h` receive-header decode, `octeon_device.c` dispatch lookup, and chip-specific register setup in `fn_list`.
- Integration role: this is the ingress engine below NAPI/tasklet/dispatch. It converts DMA-completed ring entries into either direct NIC receive callbacks or deferred slow-path dispatch callbacks.
- Risks: refill and recycling logic is intricate and handles partial OOM conditions; slow-path dispatch is queued on `dispatch_list` and executed after the main packet loop; large-packet assembly and page reuse depend on helpers not shown here.
- Study notes: follow one packet through `octeon_droq_check_hw_for_pkts()` -> `octeon_droq_fast_process_packets()` -> either direct `ops.fptr` or `octeon_droq_dispatch_pkt()` -> deferred dispatch callback.

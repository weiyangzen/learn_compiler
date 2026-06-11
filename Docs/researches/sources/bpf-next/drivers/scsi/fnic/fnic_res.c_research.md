# Research: sources/bpf-next/drivers/scsi/fnic/fnic_res.c

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_res.c`
Purpose: reads firmware-provided configuration, counts resources, allocates/frees queue/CQ/interrupt objects, and initializes hardware queue topology.

- Important symbols: `fnic_get_vnic_config()`, `fnic_get_res_counts()`, `fnic_alloc_vnic_resources()`, `fnic_free_vnic_resources()`, `fnic_set_nic_config()`.
- Configuration handling: `GET_CONFIG` pulls each `vnic_fc_config` field individually via `vnic_dev_spec`; values are clamped/aligned to driver-supported ranges; if role flags are unset, initiator mode is forced; `wq_copy_count` defaults to 1 for older firmware.
- Resource model: one raw WQ for FCS frames, multiple copy WQs for SCSI I/O, multiple RQs for RX frames, one CQ per queue, plus interrupt resources. `fnic_alloc_vnic_resources()` also binds CQ interrupt offsets according to IRQ mode and primes stats memory.
- Dependencies: vNIC resource alloc/init APIs, queue descriptor types, `fcpio_host_req`, and constants from the broader FNIC stack.
- Integration role: concrete hardware resource constructor used during probe and cleanup; its queue count decisions must match `fnic_isr.c` and the I/O paths in `fnic_scsi.c`/`fnic_fcs.c`.
- Risks: resource counts are partially firmware-derived and partially rewritten by interrupt-mode selection, so mismatches can propagate; copy-WQ init always uses CQ index `0` at queue-init time, leaving actual completion routing to separate CQ structures.
- Study notes: compare this with `fnic_res.h` to see how low-level queue descriptor formatting sits directly above these resource objects.

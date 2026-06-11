# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/bnxt_re.h

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/bnxt_re.h`
- Purpose: core driver-wide header defining device state, resource limits, pacing knobs, helper macros, and cross-file interfaces.
- Important symbols: `struct bnxt_re_dev` is the central object. Key embedded subsystems are `ib_device`, `bnxt_qplib_rcfw`, `bnxt_qplib_res`, `bnxt_qplib_dev_attr *dev_attr`, NQ records, pacing state, debugfs dentries, resource hashes, and recovery/status flags.
- Dependencies: RDMA core, kernel networking, Broadcom `bnxt` Ethernet support, and the local `hw_counters.h`. Many helpers depend on `qplib` capability predicates like `bnxt_qplib_is_chip_gen_p5_p7()`.
- Integration role: this is the shared state contract for verbs, debugfs, stats, and control-path code. Constants such as `BNXT_RE_MAX_MR_SIZE`, `BNXT_RE_DEFAULT_ACK_DELAY`, and per-chip context sizes shape user-visible verbs behavior.
- Risks: heavy feature branching by chip generation, virtualization state, and firmware interface version means subtle behavior differences are spread through consumers. Bitflag indexes in `flags` are ABI-like internal contracts and must stay consistent.
- Study notes: `bnxt_re_read_context_allowed()` and the context-size macros show explicit support for firmware-assisted context reads on newer chips; `BNXT_RE_HWRM_CMD_TIMEOUT()` exposes chip-driven timeout policy.

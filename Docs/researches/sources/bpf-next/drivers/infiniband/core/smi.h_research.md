# Research: sources/bpf-next/drivers/infiniband/core/smi.h

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/smi.h`
Purpose: internal declarations and small inline helpers for SMI directed-route handling.

- Important symbols: enums `smi_action` and `smi_forward_action`, declarations for send/recv/forward helpers, and inline `smi_check_local_smp()` / `smi_check_local_returning_smp()`.
- Dependencies: `rdma/ib_smi.h` and device `process_mad` capability.
- Integration role: exposes `smi.c` logic to the MAD stack and lets callers cheaply test whether a local SMA/SM should handle a packet.
- Risks: minimal; semantics depend on correct `hop_ptr`/direction state from callers.
- Study notes: useful as the behavioral summary of `smi.c`.

# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_type.h

Source group: `group-002485-4cb571f2381f`
Grouped report: `Docs/researches/groups/group-002485-4cb571f2381f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_type.h`
- Core FM10K hardware/model header: device IDs, register map, bit masks, enums, queue/descriptor formats, stats structures, PF/VF ops tables, and the top-level `fm10k_hw`.
- Important symbols: register definitions (`FM10K_*`), `struct fm10k_hw`, `struct fm10k_mac_info`, `struct fm10k_iov_info`, `struct fm10k_vf_info`, `struct fm10k_mac_ops`, `struct fm10k_iov_ops`, descriptor layouts, and VF mode flag macros.
- Dependencies: Linux integer/ethernet types and mailbox definitions from `fm10k_mbx.h`.
- Integration role: all FM10K implementation files in this group consume this header as the authoritative hardware ABI and software object model.
- Risks: this is effectively the contract between driver logic and silicon; register constants, bitfields, and packed descriptor layouts are brittle. Several mechanisms are intentionally overloaded, notably `TDLEN` carrying VF ITR scale during bootstrap.
- Study notes: `fm10k_vf_info.mbx` must remain the first field because PF code casts mailbox pointers back to VF state; `FM10K_VF_FLAG_*` splits capability bits from enabled-mode bits; `fm10k_hw_stats` only allocates queue stats for PF-visible queues (`FM10K_MAX_QUEUES_PF`).

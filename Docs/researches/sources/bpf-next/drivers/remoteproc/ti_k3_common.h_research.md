# Research: sources/bpf-next/drivers/remoteproc/ti_k3_common.h

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/ti_k3_common.h`
- Header for TI K3 shared driver state and exported helper functions.
- Important symbols: memory description structs `k3_rproc_mem`, `k3_rproc_mem_data`, device descriptor `k3_rproc_dev_data`, runtime state `k3_rproc`, and declarations for the common helpers in `ti_k3_common.c`.
- Dependencies: reset/mailbox/TI-SCI types and public remoteproc types.
- Integration role: defines the contract between generic K3 helpers and per-core drivers (`ti_k3_dsp_remoteproc.c`, `ti_k3_m4_remoteproc.c`, and likely similar R5 code outside this subset).
- Risks: `dev_addr` fields are `u32`, so callers assume addressability fits 32-bit remote address space; `boot_align_addr` is driver policy and must match hardware boot-vector rules exactly.
- Study notes: use this header to decode what per-driver `match_data` is actually configuring.

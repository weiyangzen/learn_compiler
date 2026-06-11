# Research: sources/bpf-next/include/rdma/signature.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/signature.h`
- Purpose: defines RDMA signature offload metadata, centered on T10-DIF/T10-PI protection information.
- Important symbols: capability enums `ib_signature_prot_cap` and `ib_signature_guard_cap`; layout descriptors `struct ib_t10_dif_domain`, `struct ib_sig_domain`, and `struct ib_sig_attrs`; error reporting via `struct ib_sig_err` and `enum ib_sig_err_type`.
- Dependencies/integration: consumed by signature-aware data path APIs such as `rdma_rw_ctx_signature_init()` from `rw.h`.
- Risks: these structs are protocol-facing descriptors, so mismatched `meta_length`, `check_mask`, block guard type, or escape/remap flags can produce silent integrity mismatches rather than obvious transport failures.
- Study notes: the `check_mask` constants map directly onto the 8-byte PI layout; keep the guard/app-tag/ref-tag field layout in mind when reading hardware-driver code.

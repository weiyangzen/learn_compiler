# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_verbs.h

Source group: `group-001979-522fd320dae1`
Grouped report: `Docs/researches/groups/group-001979-522fd320dae1_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_verbs.h`
Purpose: shared verbs-facing definitions for the ERDMA driver. It declares capability limits, key runtime structs for ucontext/MR/QP/CQ/AH state, protocol-specific QP state enums, and the exported verbs entry points.

Important symbols/configuration:
- Capability and ABI constants: `ERDMA_MAX_PD`, `ERDMA_MAX_SEND_WR`, `ERDMA_MAX_INLINE`, `ERDMA_MAX_FRMR_PA`, `ERDMA_MR_MAX_MTT_CNT`, `ERDMA_MAX_INLINE_MTT_ENTRIES`.
- Core storage types: `struct erdma_mem`, `struct erdma_mtt`, `struct erdma_mr`, `struct erdma_qp`, `struct erdma_cq`, `struct erdma_ucontext`.
- Protocol/state definitions: `enum erdma_qps_iwarp`, `enum erdma_qps_rocev2`, and corresponding modify-mask enums.
- Access translation helper `to_erdma_access_flags()` compresses IB access flags into ERDMA-specific bits.
- Convenience casts/helpers: `to_eqp()`, `to_ecq()`, `to_emr()`, `erdma_device_iwarp()`, `erdma_device_rocev2()`, `erdma_check_gid_attr()`.

Dependencies:
- Includes only `erdma.h` directly, but its types assume ib_core (`struct ib_qp`, `struct ib_mr`, `struct ib_ucontext`, `struct rdma_user_mmap_entry`) and net/RDMA constants are available through that include chain.

Integration role:
- Defines the in-memory contract between `erdma_verbs.c` and the rest of the driver. Other files can manipulate `erdma_qp`/`erdma_cq` internals, protocol state, and refcounted resource ownership through this header.

Risks:
- Several unions overlay kernel and userspace resource layouts (`erdma_qp`, `erdma_cq`); lifecycle mistakes can easily free the wrong branch.
- MTT representation mixes continuous and scatter-backed modes in one struct with anonymous union members, which makes invariant tracking important.
- QP state enums and masks are protocol-specific; incorrect cross-protocol use would silently misprogram hardware.

Study notes:
- Treat this as the map for `erdma_verbs.c`: most of that file’s fields are defined here.
- The header makes clear that ERDMA supports both iWARP and RoCEv2, but not with symmetric state/configuration detail.

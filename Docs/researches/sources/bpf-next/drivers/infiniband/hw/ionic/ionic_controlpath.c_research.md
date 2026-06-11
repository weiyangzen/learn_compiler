# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_controlpath.c

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_controlpath.c`
- Purpose: main RDMA verbs control path for the ionic driver: ucontext/mmap, PD/AH/MR/CQ/QP allocation and destroy flows, queue validation, doorbell/CMB mapping, and query/modify commands.
- Important symbols/configuration: resource ID allocators (`ionic_get_*` / `ionic_put_*`) manage PD/AH/MR/QP/CQ/DB IDs; `ionic_mmap_entry_insert()` registers userspace mappings; `ionic_build_hdr()` / `ionic_set_ah_attr()` translate between `rdma_ah_attr` and wire headers; `ionic_create_*_cmd` helpers marshal admin WQEs; `ionic_qp_sq_init()` / `ionic_qp_rq_init()` validate user/kernel queue descriptors, optional CMB placement, and page-table setup.
- Dependencies: depends on the admin transport in `ionic_admin.c`, page-table helpers, shared queue helpers, CMB allocation APIs, RDMA core uverbs/umem helpers, and firmware command/opcode/layout definitions.
- Integration role: this file is the verbs-facing layer that turns Linux RDMA objects into firmware-admin commands and device-visible page tables. It is effectively the core control-plane implementation for the ionic driver.
- Risks: large ABI surface to userspace: queue descriptors, mmap offsets, CMB flags, response structs, and optional UDMA masks; CMB placement has multiple policy bits (`ENABLE`, `REQUIRE`, `EXPDB`, `WC`, `UC`) with fallback behavior that can silently downgrade features; QP/CQ resource placement is tied to UDMA grouping and shared bitmap allocators.
- Study notes: split study into object families. `ucontext`/`mmap` explain userspace doorbells, MR code explains page-table registration strategy, and CQ/QP code explains how the driver multiplexes per-UDMA queues and optional CMB-backed buffers.

# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_main.c

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_main.c`
- Purpose: top-level HNS RoCE device lifecycle and `ib_device_ops` wiring. It bridges netdev events, user context/mmap setup, device/port queries, HEM/HCA initialization, and teardown.
- Important symbols/configuration: `hns_roce_init()` / `hns_roce_exit()` define the bring-up/tear-down sequence; `hns_roce_register_device()` composes ops conditionally from capability flags and PCI revision; `hns_roce_alloc_ucontext()` exposes userspace config bits and UAR mmap state; `hns_roce_mmap()` only permits registered DB/DWQE mappings; `hns_roce_query_device()` and `hns_roce_query_port()` project capability flags into RDMA core attributes.
- Dependencies: depends heavily on `hr_dev->hw` callback table (`set_mac`, `set_gid`, `init_eq`, `hw_init`, counter queries, SRQ/QP/MR ops), on HEM helpers, bond helpers, RDMA core uverbs/mmap helpers, and Linux netdev notifier APIs.
- Integration role: this is the hub joining hardware-specific backends with generic InfiniBand/RDMA core. It also decides optional feature exposure: FRMR, SRQ, XRC, HW stats, restrack, bond support, CQ moderation limits, and inline feature flags returned to userspace.
- Risks: many paths are feature- and revision-gated, so behavioral differences across HIP08/HIP09 are easy to miss; some cleanup is manual and branchy (`goto` unwinds for UAR, mutexes, HEM, EQ, CMQ); netdev/bond state caching uses explicit locking and event dispatch, so stale port-state edge cases are plausible.
- Study notes: track the initialization order carefully: CMQ -> profile -> command layer -> EQ -> HEM -> HCA tables -> HW init -> IB registration. For userspace ABI, the relevant pieces are `alloc_ucontext`, `mmap`, and the `ib_device_ops` sets assembled at registration time.

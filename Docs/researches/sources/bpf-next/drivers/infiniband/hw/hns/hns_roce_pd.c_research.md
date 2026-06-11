# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_pd.c

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_pd.c`
- Purpose: simple ID management for PDs, UARs, and XRCDs.
- Important symbols/configuration: `hns_roce_init_pd_table()`, `hns_roce_init_uar_table()`, and `hns_roce_init_xrcd_table()` seed IDA ranges from capability-reserved counts; `hns_roce_alloc_pd()` copies `pdn` to userspace; `hns_roce_uar_alloc()` computes logical and physical UAR index mapping and records doorbell BAR PFNs.
- Dependencies: depends on capability fields in `hr_dev->caps`, PCI BAR layout, IDA allocators, and `dfx_cnt` for XRCD failure accounting.
- Integration role: these allocators are foundational for later object creation in QP/CQ/MR/ucontext code. `hns_roce_uar_alloc()` also feeds mmap-visible doorbell addressing.
- Risks: allocation failures are flattened to `-ENOMEM` even when underlying `ida_alloc_range()` returns other negatives; UAR physical index remapping is hardware-specific and easy to misuse if caps change.
- Study notes: the file is intentionally narrow. The main interesting path is UAR allocation because it leaks device addressing details upward.

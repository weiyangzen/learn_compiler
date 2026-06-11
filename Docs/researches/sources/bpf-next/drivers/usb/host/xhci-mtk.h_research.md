# Research: sources/bpf-next/drivers/usb/host/xhci-mtk.h

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-mtk.h`
- Purpose: MTK-private data structures and scheduler-related declarations shared across MTK xHCI source files.
- Important symbols/config: `BULK_CLKS_NUM`, `BULK_VREGS_NUM`, scheduler sizing constants (`XHCI_MTK_MAX_ESIT`, `SCH_EP_HASH_BITS`), scheduling structs `mu3h_sch_tt`, `mu3h_sch_bw_info`, `mu3h_sch_ep_info`, IPPC register layout `struct mu3c_ippc_regs`, and driver state `struct xhci_hcd_mtk`.
- Dependencies: generic xHCI types from `xhci.h`, Linux clocks/regulators/hashtable/list APIs, and external scheduler functions declared here but implemented elsewhere.
- Integration role: defines the ABI between MTK bus glue and MTK bandwidth scheduler code; `hcd_to_mtk()` is the key accessor used throughout `xhci-mtk.c`.
- Risks: `mu3c_ippc_regs` layout must exactly match hardware register spacing; flexible array `bw_budget_table[]` implies custom allocation discipline outside this header.
- Study notes: the scheduler model treats HS root ports as one bandwidth domain and SS ports as separate IN/OUT domains; comments explain how MTK stores scheduling metadata in reserved endpoint-context dwords.

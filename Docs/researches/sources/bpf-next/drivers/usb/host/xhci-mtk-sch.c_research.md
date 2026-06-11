# Research: sources/bpf-next/drivers/usb/host/xhci-mtk-sch.c

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-mtk-sch.c`
- Purpose: MediaTek-specific periodic bandwidth scheduler that computes and programs endpoint scheduling metadata for HS/FS/LS/SS traffic, especially split transactions behind TTs.
- Important symbols: `create_sch_ep()`, `setup_sch_info()`, `check_sch_bw()`, `alloc_sch_portion_of_frame()`, `alloc_sch_microframes()`, `load_ep_bw()`, TT helpers (`find_tt()`, `drop_tt()`), and the hook entry points `xhci_mtk_add_ep()`, `xhci_mtk_check_bandwidth()`, `xhci_mtk_reset_bandwidth()`.
- Dependencies: `xhci-mtk.h` private scheduler structs, xHCI endpoint contexts, USB TT topology, and vendor use of endpoint-context `reserved[0/1]` fields as scheduler output.
- Integration role: wraps generic add/drop/check-bandwidth flows and writes MTK-specific packet/count/offset/repeat state into endpoint contexts before generic bandwidth validation commits.
- Risks/study notes: policy is heavily hardware-specific and encodes USB split-transaction assumptions directly; `decode_ep()` uses a static buffer for logging; TT bookkeeping must stay balanced with endpoint lifecycle; the key flow is add endpoint -> build `sch_ep` -> `xhci_mtk_check_bandwidth()` -> write reserved fields.

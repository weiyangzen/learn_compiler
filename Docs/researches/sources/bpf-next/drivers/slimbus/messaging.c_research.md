# Research: sources/bpf-next/drivers/slimbus/messaging.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/slimbus/messaging.c`
- Purpose: messaging/transaction layer for SLIMbus value/info transfers and generic controller-originated message sends, including TID allocation and synchronous completion handling.
- Key symbols/config: `slim_msg_response()`, `slim_alloc_txn_tid()`, `slim_free_txn_tid()`, `slim_do_transfer()`, `slim_xfer_msg()`, plus convenience APIs `slim_read()`, `slim_readb()`, `slim_write()`, `slim_writeb()`.
- Dependencies/integration: depends on controller callbacks like `xfer_msg`, runtime PM, transaction IDR state, and message layout helpers/macros from internal `slimbus.h`.
- Risks: runtime-PM voting is carefully skipped for clock-pause sequencing and otherwise tied to TID lifecycle; timeout handling explicitly frees TIDs and can race with late responses; sanity checks cap value/info transfers at 16 bytes and 0xC00 offset.
- Study notes: the important split is between raw controller transactions (`slim_do_transfer`) and higher-level value/info element access (`slim_xfer_msg` + read/write wrappers).

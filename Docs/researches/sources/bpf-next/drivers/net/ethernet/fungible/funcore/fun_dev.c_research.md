# Research: sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_dev.c

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_dev.c`
- Purpose: core PCI/device-management layer for Fungible adapters; initializes the NVMe-like admin interface, IRQ allocation, admin command submission/completion, resource queries/binds, service work, and enable/disable lifecycle.
- Important symbols/config: `fun_dev_enable()/fun_dev_disable()` are the top-level lifecycle; `fun_enable_admin_queue()` sets up admin SQ/CQ/RQ and NVMe admin registers (`AQA/ASQ/ACQ/CC/CSTS`); `fun_submit_admin_cmd()` and `fun_submit_admin_sync_cmd()` implement async/sync admin RPCs on top of `sbitmap_queue` tags and completion callbacks; `fun_get_res_count()`, `fun_res_destroy()`, `fun_bind()` are common higher-level admin helpers.
- Dependencies/integration: depends on PCI, NVMe register definitions, DMA, `fun_queue.*` for queue mechanics, and packed HCI request/response types from `fun_hci.h`; intended as the shared substrate for higher-level drivers like `funeth`.
- Risks/study notes: the admin path is a binary protocol engine, so endianness and `len8` sizing are critical; synchronous timeout handling can shut down further command submission via `fun_admin_stop()`; `sqhd == 0xffff` is treated as an admin event rather than a normal completion; controller readiness logic mirrors NVMe semantics and is central to bring-up/debug.

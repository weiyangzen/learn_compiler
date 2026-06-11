# Research: sources/bpf-next/drivers/net/ethernet/airoha/airoha_npu.c

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_npu.c`
- Platform driver for the Airoha NPU: maps registers, loads firmware, boots cores, handles mailbox and watchdog IRQs, and exposes a service API (`npu->ops`) to PPE and WLAN users.
- Important symbols: firmware names and size caps, mailbox register definitions, `airoha_npu_send_msg()`, firmware loaders, PPE-facing helpers (`airoha_npu_ppe_init/deinit`, stats setup, FOE commit), WLAN message helpers, `airoha_npu_get()/put()`, and `airoha_npu_probe()`.
- Dependencies: DT bindings (`airoha,npu`, `firmware-name`, reserved memory names), regmap MMIO, DMA mapping, platform IRQs, firmware loader, workqueues, and struct definitions from `airoha_eth.h`.
- Integration role: sits between kernel drivers and opaque NPU firmware; PPE offload setup in `airoha_ppe.c` is delegated through mailbox RPCs, and WLAN code can reuse reserved-memory and queue/IRQ helpers via exported ops.
- Risks/study notes: mailbox code is hardwired to `core = 0` with a `FIXME`; firmware-name array order and reserved-memory naming are ABI-sensitive; stats setup trusts firmware-returned IO addresses; watchdog dumps are intentionally tiny and only expose PC/SP/LR.

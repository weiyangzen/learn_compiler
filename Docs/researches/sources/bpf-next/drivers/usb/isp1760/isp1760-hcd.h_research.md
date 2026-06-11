# Research: sources/bpf-next/drivers/usb/isp1760/isp1760-hcd.h

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/isp1760-hcd.h`
Purpose: host-controller private declarations for the ISP1760 HCD.

Important symbols/configuration:
- `struct isp1760_slotinfo` links hardware PTD slots back to software `qh/qtd`.
- `struct isp1760_memory_layout` and `struct isp1760_memory_chunk` describe the on-chip payload RAM allocator.
- `enum isp1760_queue_head_types` separates control, bulk, and interrupt endpoint queues.
- `struct isp1760_hcd` holds MMIO base, regmap fields, slot arrays, done maps, payload pool, queue lists, and root-hub/schedule metadata.
- `DEFAULT_I_TDPS` sets periodic schedule size to 1024.

Dependencies/integration:
- Shared by `isp1760-core.c` and `isp1760-hcd.c`.
- Stubbed inline register/unregister helpers compile out host support when `CONFIG_USB_ISP1760_HCD` is disabled.

Risks:
- `memory_pool` sizing depends on `ISP176x_BLOCK_MAX`; mismatch with layouts would break payload allocation.
- `int_done_map` / `atl_done_map` are `int`, but bitmaps depend on `slot_num` and chip variant.

Study notes:
- This header is the map of all HCD state; cross-reference it while reading the scheduler in `isp1760-hcd.c`.

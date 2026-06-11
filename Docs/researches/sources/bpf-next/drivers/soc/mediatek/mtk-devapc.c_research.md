# Research: sources/bpf-next/drivers/soc/mediatek/mtk-devapc.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-devapc.c`
Purpose: Device APC violation logger/IRQ handler for MediaTek infra access protection hardware.

Important symbols/config:
- Context is parameterized by `struct mtk_devapc_data` containing violation-count and register offsets.
- `devapc_sync_vio_dbg()` performs the hardware “shift” mechanism to move stored violation data into visible debug registers.
- `devapc_extract_vio_dbg()` decodes `vio_dbg0/vio_dbg1` into bus master/domain/address logging.
- Supports `mt6779` and `mt8186` via `of_device_id`.

Dependencies/integration:
- Platform driver using MMIO, IRQ, clock enablement, and OF matching.
- Runtime flow: map registers, enable infra clock, request IRQ, start APC, dump and clear violations on interrupt.

Risks/study notes:
- `devapc_sync_vio_dbg()` returns `false/true` from an `int`-typed function; intentional enough for loop use, but semantically loose.
- `mtk_devapc_probe()` checks `IS_ERR(node)` on `pdev->dev.of_node`; device tree nodes are normally NULL, not error pointers.
- Logging is informational only; no policy enforcement or recovery is visible here.

# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hnae.c

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hnae.c`
- Purpose: core HNAE framework implementation. It registers the `hnae` device class, manages AE device discovery by firmware node, allocates ring descriptors/buffers, and owns handle/queue lifetime.
- Important symbols/config: `hnae_bops` is the default buffer-op vtable; `hnae_get_handle()` / `hnae_put_handle()` are the main framework entry points; `hnae_ae_register()` validates mandatory AE ops (`get_handle`, `toggle_ring_irq`, `get_status`, `adjust_link`) before exposing an AE device.
- Dependencies/integration: depends on `hnae.h` types plus Linux class/device/DMA APIs; integrates AE-specific logic through `struct hnae_ae_ops` callbacks and optional custom `struct hnae_buf_ops`.
- Risks/study notes: queue/ring init has careful rollback, but `hnae_get_handle()` returns `ERR_PTR(-ENOMEM)` on any queue-init failure, losing the original error. RX-only buffer freeing in `hnae_fini_ring()` means TX buffer lifetime is expected to be handled elsewhere. `find_ae()` matches OF or ACPI fwnodes only.

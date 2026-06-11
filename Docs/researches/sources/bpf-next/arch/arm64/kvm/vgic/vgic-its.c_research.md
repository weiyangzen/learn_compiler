# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-its.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-its.c`

- Purpose: full emulation of GICv3 ITS for arm64 KVM, including guest MMIO register model, command queue execution, LPI/device/collection bookkeeping, MSI injection, translation caching, and save/restore of ITS tables into guest RAM.
- Important symbols/config:
  - `struct vgic_its_abi` plus `its_table_abi_versions[]` define ABI-specific table entry sizes and save/restore hooks; only ABI v0 is present (`ABI_0_ESZ == 8`).
  - `vgic_add_lpi()`, `update_lpi_config()`, `update_affinity()` manage `struct vgic_irq` instances for LPIs, including property-table reads and host VLPI updates.
  - ITS object model is list-based: `its_device`, `its_ite`, `its_collection`, searched by `find_its_device()`, `find_ite()`, `find_collection()`.
  - MSI fast path uses `translation_cache` keyed by `(devid,eventid)` via `vgic_its_check_cache()` / `vgic_its_cache_translation()`.
  - Command handlers implement guest ITS ops: `MAPD`, `MAPC`, `MAPI/MAPTI`, `MOVI`, `DISCARD`, `CLEAR`, `MOVALL`, `INT`, `INV`, `INVALL`.
- Dependencies/integration:
  - Strongly coupled to common VGIC IRQ state (`vgic_get_irq`, `vgic_queue_irq_unlock`, `vgic_put_irq`), v3 LPI helpers (`vgic_v3_lpi_sync_pending_status()`), MMIO tables in `vgic-mmio.*`, KVM device API, and GICv4/v4.1 hooks (`its_map_vlpi`, `its_prop_update_vlpi`, `its_invall_vpe`).
  - Registers as a KVM device through `kvm_arm_vgic_its_ops`; `kvm_vgic_register_its_device()` is called from VGIC v3 device registration.
- Risks:
  - Concurrency is nontrivial: `its_lock`, `cmd_lock`, IRQ spinlocks, SRCU/RCU, and xarray refs all interact; cache invalidation and refcount correctness are central.
  - Save/restore accepts guest-provided table layouts; helpers like `vgic_its_check_id()` and `scan_its_table()` are the main integrity barrier.
  - Many guest-invalid cases are intentionally ignored or mapped to architectural “unpredictable” behavior; migration/debugging edge cases likely live here.
  - Hardware-backed LPIs (`irq->hw`) fork many paths and can fail save/restore if GICv4.1 support is missing.
- Study notes:
  - Read in this order: object model/finders, MSI injection path, command dispatch, MMIO register handling, then save/restore helpers.
  - The clearest state transitions are around `MAPD/MAPC/MAPI`, which create the full ITS graph: device -> ITE -> LPI -> collection/vCPU.

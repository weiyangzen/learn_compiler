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

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-kvm-device.c`

- Purpose: KVM device-API front-end for VGIC v2/v3/v5 and ITS exposure to userspace. It validates attributes, routes register accesses, sets guest-visible MMIO base addresses, and registers per-version `kvm_device_ops`.
- Important symbols/config:
  - `vgic_check_iorange()` centralizes alignment/overflow/IPA-range validation for all VGIC/ITS base addresses.
  - `kvm_vgic_addr()` handles shared address attributes, including v3 redistributor region encoding (`KVM_VGIC_V3_ADDR_TYPE_REDIST_REGION`).
  - `vgic_set_common_attr()` / `vgic_get_common_attr()` implement generic groups such as `ADDR`, `NR_IRQS`, and `CTRL`.
  - Version-specific attr accessors: `vgic_v2_attr_regs_access()` and `vgic_v3_attr_regs_access()`.
  - `kvm_register_vgic_device()` chains registration of v2, v3+ITS, or v5 device ops.
- Dependencies/integration:
  - Depends on per-version MMIO helpers from `vgic-mmio-v2.c` / `vgic-mmio-v3.c`, and setup helpers like `vgic_init()`, `vgic_v3_set_redist_base()`, `vgic_v3_save_pending_tables()`, `kvm_vgic_register_its_device()`.
  - Acts as the userspace ABI boundary for migration/state manipulation.
- Risks:
  - Locking order matters: `slots_lock`, `kvm->lock`, `config_lock`, and all-vCPU stopping are used differently per attribute path.
  - Pre-init exceptions are explicit and narrow (`reg_allowed_pre_init()`); user tooling must respect initialization ordering.
  - v5 support is intentionally restrictive; many attribute groups return `-ENXIO`.
- Study notes:
  - Best read as the control-plane layer above the MMIO emulation files.
  - Useful anchor points are `kvm_vgic_addr()`, `vgic_v3_attr_regs_access()`, and the `*_has_attr()` functions, which define the exposed ABI surface.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio-v2.c`

- Purpose: guest MMIO model for VGICv2 distributor and CPU interface, plus corresponding userspace register-access paths.
- Important symbols/config:
  - `vgic_mmio_read_v2_misc()` / `vgic_mmio_write_v2_misc()` implement `GIC_DIST_CTRL`, `CTR`, `IIDR`.
  - `vgic_mmio_uaccess_write_v2_misc()` uses IIDR revision writes to opt userspace into writable interrupt groups (`v2_groups_user_writable`), preserving migration compatibility.
  - SGI handling is explicit: `vgic_mmio_write_sgir()`, `vgic_mmio_read_sgipend()`, `vgic_mmio_write_sgipend{s,c}()`.
  - CPU interface state is mapped through `vgic_get_vmcr()` / `vgic_set_vmcr()` in `vgic_mmio_{read,write}_vcpuif()`.
  - Register layout is table-driven via `vgic_v2_dist_registers[]` and `vgic_v2_cpu_registers[]`.
- Dependencies/integration:
  - Relies on common MMIO helpers from `vgic-mmio.c` for enable/pending/active/priority/config behavior.
  - Hooks into KVM MMIO bus via `vgic_v2_init_dist_iodev()` and `vgic_v2_init_cpuif_iodev()`.
- Risks:
  - SGI semantics are architecture-specific and lossy in some migration/uaccess cases; source tracking is only approximate.
  - CPU target writes (`ITARGETSR`) pick first set bit as `target_vcpu`; behavior assumes classic GICv2 targeting rules.
  - IIDR-based behavior gating is compatibility-sensitive.
- Study notes:
  - This file is mostly a thin v2-specific veneer over the generic MMIO core.
  - Compare the register tables with `vgic-mmio-v3.c` to see which behaviors are shared versus architecture-specific.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio-v3.c`

- Purpose: guest MMIO model for VGICv3 distributor and redistributors, including LPI property/pending-base registers, redistributor control, SGI dispatch, redistributor region registration, and some ITS capability exposure.
- Important symbols/config:
  - Generic byte helpers `extract_bytes()` and `update_64bit_reg()` are used across VGIC/ITS register emulation.
  - Capability helpers: `vgic_has_its()`, `vgic_supports_direct_msis()`, `system_supports_direct_sgis()`, `vgic_supports_direct_sgis()`.
  - Distributor misc handlers expose GICD_CTLR/TYPER/TYPER2/IIDR, including `nASSGIreq`/`nASSGIcap` support.
  - Redistributor LPI control centers on `vgic_lpis_enabled()`, `vgic_mmio_write_v3r_ctlr()`, `vgic_mmio_write_propbase()`, `vgic_mmio_write_pendbase()`, `vgic_mmio_write_invlpi()`, `vgic_mmio_write_invall()`.
  - Redistributor region registration flow is `vgic_v3_alloc_redist_region()` -> `vgic_register_all_redist_iodevs()` -> `vgic_register_redist_iodev()`.
- Dependencies/integration:
  - Calls into ITS/LPI code (`vgic_enable_lpis`, `vgic_its_inv_lpi`, `vgic_its_invall`) and common MMIO helpers.
  - Supplies register tables consumed by `vgic-mmio.c` and userspace register access in `vgic-kvm-device.c`.
- Risks:
  - PROPBASER/PENDBASER updates are lockless `cmpxchg64` loops and intentionally undefined once LPIs are enabled.
  - Direct SGI support mutates behavior of GICD_CTLR/TYPER2 and later v4/v4.1 flows.
  - Redistributor region setup is sensitive to ordering, overlap, and “legacy single region vs indexed regions” rules.
- Study notes:
  - The most important mental model is that v3 splits state across distributor and per-vCPU redistributors, unlike v2.
  - LPI lifecycle spans this file plus `vgic-its.c`; read them together.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio.c`

- Purpose: common MMIO/register-state engine shared by VGIC versions. It implements per-IRQ register semantics, userspace register access plumbing, MMIO dispatch, register lookup, and VMCR abstraction across v2/v3/v5.
- Important symbols/config:
  - Core register operations: group, enable, pending, active, priority, config, and line-level info.
  - `__read_pending()`, `__set_pending()`, `__clear_pending()` encapsulate tricky differences between guest access, userspace access, level IRQs, HW-backed IRQs, and v2 SGIs.
  - Active-state access is guarded by `vgic_access_active_prepare()/finish()` to avoid races with in-flight LR state.
  - `vgic_find_mmio_region()`, `vgic_get_mmio_region()`, `vgic_uaccess()`, `dispatch_mmio_{read,write}()` form the table-driven MMIO/uaccess framework.
  - `vgic_set_vmcr()` / `vgic_get_vmcr()` abstract version-specific CPU-interface control register layouts.
- Dependencies/integration:
  - Depends on `struct vgic_register_region` from `vgic-mmio.h`, device-specific region arrays from v2/v3 files, and lower VGIC IRQ helpers from `vgic.h`.
  - Central dispatch layer for KVM’s `kvm_io_gic_ops`.
- Risks:
  - This is where most shared behavioral subtleties live: pending vs line level, active-state migration correctness, mapped physical IRQ resampling, endianness conversions.
  - Functions often distinguish guest MMIO from userspace save/restore; mixing those semantics would break migration ABI.
- Study notes:
  - This file is the best entry point for understanding `struct vgic_irq` state transitions.
  - Follow one register class at a time: enable, pending, active, priority, config.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio.h`

- Purpose: shared interface/header for VGIC MMIO emulation. It defines register-region descriptors, access flags, IRQ-address mapping macros, and exported helper prototypes.
- Important symbols/config:
  - `struct vgic_register_region` supports both normal VGIC and ITS register callbacks, plus optional userspace-specific read/write handlers.
  - `VGIC_ACCESS_{8bit,32bit,64bit}` encode allowed access widths.
  - `VGIC_ADDR_TO_INTID(addr, bits)` and related macros convert register offsets into interrupt IDs for per-IRQ register blocks.
  - Descriptor-construction macros (`REGISTER_DESC_WITH_*`) are heavily used by v2/v3/ITS register tables.
- Dependencies/integration:
  - Shared by all MMIO implementation files and indirectly by device-API code.
  - Exposes helper APIs such as `extract_bytes()`, `update_64bit_reg()`, `vgic_uaccess()`, and sanitizers for BASER/cacheability fields.
- Risks:
  - The unioned function pointers require callers to respect `iodev_type`; misuse would be type-unsafe.
  - Address-to-INTID macros assume power-of-two bits-per-IRQ layouts.
- Study notes:
  - Small file, but it defines the table-driven pattern used throughout the VGIC subsystem.
  - Understanding `struct vgic_register_region` makes the MMIO source files much easier to read.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v2.c`

- Purpose: VGICv2 backend tied to GICH/GICV hardware: LR programming, VMCR/APR save/restore, deactivation semantics, CPU interface mapping, and probe/registration.
- Important symbols/config:
  - LR lifecycle: `vgic_v2_compute_lr()`, `vgic_v2_populate_lr()`, `vgic_v2_fold_lr()`, `vgic_v2_fold_lr_state()`.
  - `vgic_v2_deactivate()` handles trapped DIR/deactivation when EOImode is enabled.
  - VMCR translation is explicit in `vgic_v2_set_vmcr()` / `vgic_v2_get_vmcr()`.
  - Resource mapping/probe: `vgic_v2_map_resources()`, `vgic_v2_probe()`, with static key `vgic_v2_cpuif_trap`.
- Dependencies/integration:
  - Uses shared `struct vgic_irq` state and AP-list machinery from the common VGIC core.
  - Registers v2 device ops via `kvm_register_vgic_device(KVM_DEV_TYPE_ARM_VGIC_V2)`.
  - Interfaces directly with MMIO CPU interface/device mappings and host GIC control registers (`GICH_*`).
- Risks:
  - GICv2 SGI semantics are notably awkward; code comments explicitly admit lossy source restoration and migration limitations.
  - LR folding and EOICOUNT replay are correctness-critical for active/pending state.
  - Probe can fall back to trapping when GICV mapping is unsafe, affecting performance.
- Study notes:
  - Read with `vgic-mmio-v2.c`: this file is the run-time backend, while `vgic-mmio-v2.c` is the guest-visible register model.
  - Compare LR handling with `vgic-v3.c` to see what changes with ICH-based hardware.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v3-nested.c`

- Purpose: nested virtualization support for GICv3 when an L1 guest exposes a virtual EL2 to L2. It shadows L1’s virtual GIC state, maps it onto host LRs, and forwards maintenance-interrupt state.
- Important symbols/config:
  - `struct shadow_if` stores per-CPU shadow `vgic_v3_cpu_if` state plus `lr_map` to map guest LR indices to packed host LR slots.
  - `vgic_state_is_nested()` gates the whole path based on nested context and `HCR_EL2.{IMO,FMO}`.
  - Shadow-state flows: `vgic_v3_create_shadow_state()`, `vgic_v3_load_nested()`, `vgic_v3_sync_nested()`, `vgic_v3_put_nested()`.
  - Maintenance interrupt synthesis uses `struct mi_state`, `vgic_compute_mi_state()`, `vgic_v3_get_{eisr,elrsr,misr}()`, and `vgic_v3_nested_update_mi()`.
- Dependencies/integration:
  - Integrates with normal v3 load/put in `vgic-v3.c`; nested path replaces the standard one.
  - Uses sysreg helpers (`__vcpu_sys_reg`, `write_sysreg_s`, `__gic_v3_get_lr`) and ordinary v3 deactivation for emulated HW-LR teardown.
- Risks:
  - This code relies on a shadow-copy model because L1’s EL2-visible registers may live in VNCR memory; stale or delayed visibility is explicitly acknowledged.
  - LR remapping for HW interrupts is subtle: guest pINTID is translated to host HW IRQ, then reverse-synced on exit.
  - Per-CPU shadow state implies CPU-local correctness assumptions.
- Study notes:
  - This file is specialized and easiest to understand after the non-nested v3 LR path in `vgic-v3.c`.
  - Focus first on the three phases: load shadow, run L2, sync back + inject MI to L1.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v3.c`

- Purpose: VGICv3 backend for LR programming, VMCR translation, GICv3 probe/setup, redistributor/distributor resource validation, LPI pending-table save support, and runtime trap policy.
- Important symbols/config:
  - LR lifecycle mirrors v2 with 64-bit ICH LRs: `vgic_v3_compute_lr()`, `vgic_v3_populate_lr()`, `vgic_v3_fold_lr()`, `vgic_v3_fold_lr_state()`, `vgic_v3_deactivate()`.
  - `vgic_v3_configure_hcr()` decides ICH trap/maintenance bits based on pending/active-overflow and DIR-trap needs.
  - VMCR translation in `vgic_v3_set_vmcr()` / `vgic_v3_get_vmcr()` differs depending on whether KVM is emulating v2-on-v3 or native v3.
  - Probe/trap configuration uses early params: `group0_trap`, `group1_trap`, `common_trap`, `dir_trap`, `gicv4_enable`.
  - Resource helpers include `vgic_v3_rdist_overlap()`, `vgic_v3_check_base()`, `vgic_v3_rdist_free_slot()`, `vgic_v3_map_resources()`.
- Dependencies/integration:
  - Directly consumed by `vgic-mmio-v3.c` and device registration in `vgic-kvm-device.c`.
  - Cooperates with nested v3 (`vgic-v3-nested.c`) and GICv4 (`vgic-v4.c`).
  - Uses hypervisor calls for ICH state save/restore and probe info.
- Risks:
  - Trap policy is hardware-quirk dependent; `broken_seis` and capability checks alter runtime behavior.
  - LPI pending-table save path temporarily unmaps all vPEs for GICv4.1 to fetch authoritative VLPI state.
  - Deactivation handling is delicate because EOImode and cross-CPU active SPIs interact with LR overflow.
- Study notes:
  - This is the main v3 backend file; pair it with `vgic-mmio-v3.c` and `vgic-its.c`.
  - The early-param trap configuration is worth noting because it changes guest/sysreg performance characteristics.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v4.c`

- Purpose: bridge layer for GICv4/v4.1 direct injection. It upgrades emulated LPIs/SGIs into hardware-backed VLPIs/vSGIs, manages vPE residency and doorbells, and syncs guest-visible IRQ state with ITS/GICv4 hardware.
- Important symbols/config:
  - Doorbell path: `vgic_v4_doorbell_handler()`, `DB_IRQ_FLAGS`, `vgic_v4_want_doorbell()`.
  - vSGI conversion for GICv4.1: `vgic_v4_enable_vsgis()`, `vgic_v4_disable_vsgis()`, `vgic_v4_configure_vsgis()`.
  - vPE lifecycle: `vgic_v4_init()`, `vgic_v4_teardown()`, `vgic_v4_load()`, `vgic_v4_put()`, `vgic_v4_commit()`.
  - VFIO/MSI forwarding path: `kvm_vgic_v4_set_forwarding()` and `kvm_vgic_v4_unset_forwarding()`.
- Dependencies/integration:
  - Deeply depends on ITS code (`vgic_msi_to_its`, `vgic_its_resolve_lpi`) and kernel ITS/GICv4 APIs (`its_map_vlpi`, `its_make_vpe_resident`, `its_alloc_vcpu_irqs`).
  - Extends normal VGIC IRQ state by setting `irq->hw`, `host_irq`, and vPE/vLPI associations.
- Risks:
  - Multiple fallback paths silently leave interrupts in software-emulated mode if mapping or translation fails; behavior is correct but performance-sensitive.
  - Residency, doorbell state, and nested-vCPU states interact; comments call out races around non-residency and GICv4.1.
  - `MOVI/MOVALL`-style retargeting complexity is pushed into other layers but reflected here through mapping updates.
- Study notes:
  - Best understood as an optimization layer on top of the v3 ITS/LPI model, not a separate interrupt model.
  - Follow `kvm_vgic_v4_set_forwarding()` to see how a guest LPI becomes a host-managed VLPI.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v5.c`

- Purpose: VGICv5 support, focused on system-register CPU interface and mostly hardware-managed PPIs rather than LR-based private interrupt queuing. Also registers optional v3-legacy compatibility mode on GICv5 hardware.
- Important symbols/config:
  - Probe/init path: `vgic_v5_probe()`, `vgic_v5_init()`, `vgic_v5_map_resources()`.
  - PPI capability discovery is centralized in `vgic_v5_get_implemented_ppis()` using `ppi_caps.impl_ppi_mask`.
  - PPI exposure/finalization: `vgic_v5_finalize_ppi_state()`, building `vgic_ppi_mask` and level/edge mask `vgic_ppi_hmr`.
  - Direct PPI handling uses custom IRQ ops: `vgic_v5_ppi_queue_irq_unlock()`, `vgic_v5_set_ppi_dvi()`, `vgic_v5_set_ppi_ops()`.
  - Save/restore and runtime sync center on `vgic_v5_{fold,flush}_ppi_state()`, `vgic_v5_{load,put,save_state,restore_state}()`, and a reduced `vgic_v5_{get,set}_vmcr()`.
- Dependencies/integration:
  - Reuses common VGIC structures but diverges strongly in private interrupt handling.
  - Can also register `KVM_DEV_TYPE_ARM_VGIC_V3` compatibility mode if `ARM64_HAS_GICV5_LEGACY` is present, enabling the shared v3 CPU-interface static branch.
- Risks:
  - Newer code path with substantial architectural differences; comments explicitly note unsupported nested GICv5 VMs.
  - Priority and enable semantics are simplified compared with v2/v3; only exposed/implemented PPIs are synchronized.
  - PPI handling avoids AP-list queuing, so assumptions from older VGIC code do not carry over.
- Study notes:
  - Treat this as a new backend rather than an incremental tweak to v3.
  - Key conceptual shift: PPIs are largely hardware-driven, and KVM mostly shadows/synchronizes state instead of fully emulating delivery.

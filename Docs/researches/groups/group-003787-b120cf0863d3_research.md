## `sources/bpf-next/include/linux/mm_types.h`
- Purpose: central Linux MM type/layout header for physical pages, folios, page-table descriptors, VMAs, `mm_struct`, fault/result flags, and helper accessors. This is layout-critical infrastructure.
- Important symbols/config:
  - `struct page` is the per-physical-page descriptor with heavy union overlaying for page cache, page_pool, compound/tail, ZONE_DEVICE, and `rcu_head`. `_struct_page_alignment` is config-sensitive via `CONFIG_HAVE_ALIGNED_STRUCT_PAGE`.
  - Encoded pointer helpers: `struct encoded_page`, `encode_page()`, `encoded_page_ptr()`, `encode_nr_pages()` pack metadata into low pointer bits for MMU gather/TLB teardown flows.
  - `struct folio` overlays multiple `struct page` instances; `FOLIO_MATCH` `static_assert`s enforce ABI/layout equivalence between `page` and `folio`.
  - `struct ptdesc` overlays `struct page` for page-table pages; `TABLE_MATCH` `static_assert`s and `_Generic` casts (`ptdesc_page`, `page_ptdesc`) protect aliasing assumptions.
  - `struct vm_area_struct` captures VMA metadata including `vm_mm`, `vm_page_prot`, transitional `vm_flags`/`vma_flags_t`, anon/file linkage, optional per-VMA locking state, and optional userfaultfd/PFNMAP tracking state.
  - `struct mm_struct` is the process address-space root: maple tree `mm_mt`, `mmap_lock`, page-table/accounting counters, `mm_users/mm_count`, address bounds, `rss_stat`, notifier hooks, NUMA/KSM/LRU-gen state, optional `mm_id`, and a dynamic tail `flexible_array` for cpumasks/CID state.
  - Flag/result definitions are here too: `vm_fault_t`/`enum vm_fault_reason`, `enum fault_flag`, `FOLL_*`, and `MMF_*` mm flags.
- Dependencies/integration:
  - Pulls in many core primitives: rbtree/maple tree, rwsems, RCU, per-cpu counters, bitmap helpers, page-flag layout, and `asm/mmu.h`.
  - Consumers include page allocator, rmap, fault handlers, mmap code, TLB/MMU gather, memcg, KSM, NUMA balancing, uprobes, hugetlb, LRU generation, and MMU notifiers.
- Risks:
  - Any field reorder/size change is high risk because multiple structs intentionally alias each other and are guarded only by `static_assert`s plus config-dependent layouts.
  - Low-bit pointer encoding assumes page alignment; misuse of `ENCODED_PAGE_BITS` or page alignment changes can silently corrupt metadata.
  - Transitional dual representations (`vm_flags` vs `vma_flags_t`, `folio` vs `page`) make partial migrations easy to get wrong.
  - `flexible_array` layout for `mm_cpumask`, `mm_cpus_allowed`, and CID storage is pointer-arithmetic based, so offset changes are fragile.
- Study notes:
  - Read this as a contract header, not just type definitions.
  - Follow config guards closely: `CONFIG_PER_VMA_LOCK`, `CONFIG_MEMCG`, `CONFIG_NUMA_BALANCING`, `CONFIG_MM_ID`, `CONFIG_SCHED_MM_CID`, `CONFIG_LRU_GEN_WALKS_MMU` materially change semantics and layout.
  - The `vm_area_desc`/`mmap_action` types are notable newer abstractions for driver-controlled mmap preparation.

## `sources/bpf-next/include/linux/mm_types_task.h`
- Purpose: MM-related task-embedded support types split out to avoid tighter coupling between scheduler/task headers and full MM internals.
- Important symbols/config:
  - `ALLOC_SPLIT_PTLOCKS` derives whether page-table locks are split from `SPINLOCK_SIZE`.
  - `enum { MM_FILEPAGES ... NR_MM_COUNTERS }` defines resident/swap accounting indices used by `mm_struct.rss_stat`.
  - `struct page_frag` and `struct page_frag_cache` define network/IO page-fragment allocation state, including encoded page pointer, offset, and refcount bias fields sized by `PAGE_SIZE`/word size.
  - `struct tlbflush_unmap_batch` holds arch-batched TLB-unmap state under `CONFIG_ARCH_WANT_BATCHED_UNMAP_TLB_FLUSH`.
  - `struct lazy_mmu_state` tracks nested lazy-MMU enable/pause counters.
- Dependencies/integration:
  - Included by `mm_types.h`; feeds `mm_struct` accounting and page-frag users in networking/storage fast paths.
  - Arch batching depends on `asm/tlbbatch.h`.
- Risks:
  - `page_frag_cache` field widths change with architecture and page size, so binary/layout assumptions outside helpers are unsafe.
  - `NR_MM_COUNTERS` must stay synchronized with comments and external resident-page type tables.
- Study notes:
  - This file is small but layout-sensitive; it exists mainly to keep `task_struct`-adjacent dependencies lighter.

## `sources/bpf-next/include/linux/mman.h`
- Purpose: internal mmap/mprotect flag/protection translation and VM commit accounting helpers.
- Important symbols/config:
  - Normalizes optional arch/uapi flags such as `MAP_32BIT`, `MAP_SYNC`, `MAP_HUGE_*` to zero when absent.
  - `LEGACY_MAP_MASK` defines historically accepted mmap flags when a filesystem/device does not provide `->mmap_validate()`.
  - Commit accounting globals: `sysctl_overcommit_memory`, `vm_committed_as`, optional `vm_committed_as_batch`, plus `vm_acct_memory()` / `vm_unacct_memory()`.
  - `calc_vm_prot_bits()` maps `PROT_*` to internal `VM_*`; `calc_vm_flag_bits()` maps `MAP_*` to `VM_*`, with arch hooks.
  - Validation hooks: `arch_validate_prot()`, `arch_validate_flags()`, `arch_memory_deny_write_exec_supported()`.
- Dependencies/integration:
  - Sits between UAPI `linux/mman.h`, core MM (`linux/mm.h`), and arch-specific `asm/mman.h` overrides.
  - Used by mmap/mprotect syscall paths and drivers/filesystems validating user mappings.
- Risks:
  - Silent arch overrides can change semantics substantially; default helpers are permissive.
  - `LEGACY_MAP_MASK` preserves compatibility by ignoring some flags entirely (`MAP_EXECUTABLE`, `MAP_DENYWRITE`), which is easy to miss when auditing behavior.
- Study notes:
  - `_calc_vm_trans` is the core bit-translation trick; understanding it explains how user-visible flags become `vm_flags`.

## `sources/bpf-next/include/linux/mmap_lock.h`
- Purpose: wrapper API around `mm_struct.mmap_lock` plus per-VMA locking protocol, tracing, assertions, and guard helpers.
- Important symbols/config:
  - Tracepoints and trace helpers: `mmap_lock_start_locking`, `mmap_lock_acquire_returned`, `mmap_lock_released`.
  - Basic assertions: `mmap_assert_locked()`, `mmap_assert_write_locked()`.
  - Under `CONFIG_PER_VMA_LOCK`, defines VMA lockdep integration, `mm_lock_seqcount_*()`, speculative sequence helpers, VMA read/write lock helpers, attach/detach protocol, and RCU-based lookup APIs (`lock_vma_under_rcu`, `lock_next_vma`).
  - High-level mmap lock helpers: `mmap_write_lock*`, `mmap_write_unlock`, `mmap_write_downgrade`, `mmap_read_lock*`, `mmap_read_unlock`, `mmap_lock_is_contended`.
  - `DEFINE_GUARD(mmap_read_lock, ...)` enables cleanup-scope guard usage.
- Dependencies/integration:
  - Directly depends on `mm_types.h`, `mmdebug.h`, rwsems, lockdep, rcuwait, and scheduler/mm helpers.
  - Core VMA mutation code, fault paths, RCU VMA lookup, and notifier registration use this layer instead of raw rwsem operations.
- Risks:
  - Per-VMA locking semantics are nonstandard: write acquisition is per-VMA but release is effectively via `mm_lock_seq` on mmap unlock/downgrade.
  - `vm_refcnt` state encoding is subtle; incorrect transitions can misclassify attached/detached/read-excluded states.
  - Lockdep coverage is intentionally approximate for VMA write locks.
- Study notes:
  - The comments around `vm_refcnt`, `__vma_are_readers_excluded()`, and `vma_end_write_all()` are the key to understanding the model.
  - Compare CONFIG_PER_VMA_LOCK and fallback stubs; many callers rely on the abstraction, not the implementation.

## `sources/bpf-next/include/linux/mmc/card.h`
- Purpose: card-side data structures for MMC/SD/SDIO devices, parsed register state, quirks, and physical partition metadata.
- Important symbols/config:
  - Register-decoded structs: `mmc_cid`, `mmc_csd`, `mmc_ext_csd`, `sd_scr`, `sd_ssr`, `sd_switch_caps`, `sd_ext_reg`, `sd_uhs2_config`, `sdio_cccr`, `sdio_cis`.
  - `struct mmc_part` describes eMMC boot/GP/RPMB physical partitions and area types.
  - `struct mmc_card` is the central device object: host/device linkage, OCR/RCA/type/state/quirks, parsed raw CID/CSD/SCR/SSR data, SDIO function array, speed/drive data, debugfs, partition table, and per-card workqueue.
  - Inline helpers/macros: `mmc_large_sector()`, `mmc_card_enable_async_irq()`, `mmc_card_is_blockaddr()`, `mmc_card_{mmc,sd,sdio,sd_combo}`.
- Dependencies/integration:
  - Depends on driver core (`struct device`), mod_devicetable IDs, and is consumed by MMC core, block layer, SDIO function drivers, and host drivers.
  - `struct mmc_card` bridges host capabilities with parsed card capabilities from protocol responses.
- Risks:
  - `mmc_ext_csd` packs many raw and decoded fields; callers must know whether they want normalized values or raw register bytes.
  - Quirk bits materially alter protocol behavior; missing or wrong quirk assignment can cause corruption or device lockups.
  - Physical partition info is user-visible/storage-critical.
- Study notes:
  - Use this file as the semantic model for on-card capabilities after the protocol-level constants from `mmc.h`, `sd.h`, and `sdio.h` are decoded.

## `sources/bpf-next/include/linux/mmc/core.h`
- Purpose: transport/request-layer MMC core types representing commands, data payloads, UHS-II packets, and whole requests.
- Important symbols/config:
  - `struct uhs2_command` holds native UHS-II header/arg/payload/response metadata.
  - `struct mmc_command` models one command: opcode/arg/response/flags, retries, error, busy timeout, linked `mmc_data`, linked request, and optional SDUC extended address / UHS-II command.
  - Response and command flag macros define native and SPI response types (`MMC_RSP_*`, `MMC_RSP_SPI_*`) and command classes (`MMC_CMD_*`).
  - `struct mmc_data` models data phase: timeouts, block size/count, address, flags (`MMC_DATA_*`), SG list, and host cookie.
  - `struct mmc_request` groups SBC/CMD/DATA/STOP plus completions, done callback, recovery notifier, CQE/crypto context, and an embedded `uhs2_cmd`.
  - Prototypes: `mmc_wait_for_req()`, `mmc_wait_for_cmd()`, reset helpers, timeout calculation.
- Dependencies/integration:
  - Used by host drivers (`mmc_host_ops.request*`), core scheduling, block driver request translation, CQE, and crypto.
- Risks:
  - Response flag composition directly drives controller behavior; mismatched `MMC_RSP_*` settings can mis-parse hardware responses.
  - `mmc_request` ownership/completion sequencing is cross-layer and error-sensitive.
  - UHS-II and SDUC extensions add optional fields that legacy callers may ignore.
- Study notes:
  - This is the protocol-agnostic execution container layer; pair it with opcode/bit definitions in `mmc.h`, `sd.h`, and `sdio.h`.

## `sources/bpf-next/include/linux/mmc/host.h`
- Purpose: host-controller side interface and state for the MMC subsystem, including capabilities, callbacks, power, retuning, CQE, UHS-II, and runtime state.
- Important symbols/config:
  - `struct mmc_ios` is the active electrical/protocol bus configuration: clock, vdd, bus mode, chip select, power mode, bus width, timing, signal voltage, driver type, enhanced strobe.
  - `struct mmc_host_ops` defines the host-driver contract for request submission, card detect, IRQs, tuning, voltage switch, HS400 transitions, SD Express, and UHS-II control.
  - `struct mmc_cqe_ops` defines command queue engine integration.
  - `struct mmc_host` is the central host object: caps/caps2, OCR/current, tuning state, claim/detect/IRQ state, regulators, card pointer, CQE, crypto profile, error counters, and host-private tail storage.
  - Capability bitfields are extensive: bus widths, speed modes, power behavior, UHS/HS200/HS400, SDIO IRQ behavior, CQE, crypto, SD Express/UHS-II, etc.
  - Numerous inline helpers expose host/card state (`mmc_priv`, `mmc_host_is_spi`, `sdio_irq_claimed`, `mmc_card_hs`, `mmc_card_uhs`, `mmc_card_uhs2`, `mmc_get_dma_dir`, retune helpers).
- Dependencies/integration:
  - Includes core/card/pm/UHS-II headers and the device model.
  - Used by every host controller driver and by MMC core orchestration, suspend/resume, detection, retuning, CQE, and inline crypto.
- Risks:
  - `caps`/`caps2` combinations are behavioral contracts; incorrect declaration changes probe/training/protocol paths.
  - `struct mmc_host` is large and mutable from many contexts; locking around claim, detect, IRQ, retune, and CQE state is critical.
  - `private[]` tail storage means allocation size must match driver expectations exactly.
- Study notes:
  - Read `mmc_host_ops` and `mmc_host` together; one defines what a driver must implement, the other what the core tracks around it.

## `sources/bpf-next/include/linux/mmc/mmc.h`
- Purpose: protocol constants and helpers for native MMC/eMMC commands, status bits, EXT_CSD fields, erase arguments, and bus/timing capability encodings.
- Important symbols/config:
  - Command opcodes for core MMC classes (`MMC_GO_IDLE_STATE`, `MMC_SWITCH`, `MMC_SEND_EXT_CSD`, `MMC_READ/WRITE_*`, erase/lock/app/CQ commands).
  - Helpers: `mmc_op_multi()` and `mmc_op_tuning()`.
  - R1/R1 SPI status bit definitions and `mmc_ready_for_data()`.
  - Card command class bits (`CCC_*`), CSD structure/spec versions, and a large set of `EXT_CSD_*` byte offsets and bit masks.
  - Switch access modes (`MMC_SWITCH_MODE_*`) and erase/trim/discard arguments (`MMC_*_ARG`).
- Dependencies/integration:
  - Consumed by MMC core, host drivers, block layer, and card parsing code in `mmc/card.h`.
- Risks:
  - These numeric constants are the protocol ABI; mistakes are catastrophic but often compile cleanly.
  - Many EXT_CSD fields share nearby numeric offsets; confusing raw offsets with decoded meanings is easy.
- Study notes:
  - Best read alongside `mmc/core.h` and `mmc/card.h`: this file supplies wire-level constants, those files supply execution containers and decoded state.

## `sources/bpf-next/include/linux/mmc/pm.h`
- Purpose: shared MMC/SDIO suspend/resume power-management flag definitions across host/core/function-driver layers.
- Important symbols/config:
  - `mmc_pm_flag_t` typedef.
  - `MMC_PM_KEEP_POWER` and `MMC_PM_WAKE_SDIO_IRQ`.
- Dependencies/integration:
  - Included by host and SDIO function APIs so PM capability requests can flow across subsystem layers.
- Risks:
  - Small file, but flags are cross-layer contract bits; mismatched interpretation affects suspend behavior.
- Study notes:
  - This is pure shared vocabulary, not logic.

## `sources/bpf-next/include/linux/mmc/sd.h`
- Purpose: SD-card protocol constants for commands, OCR bits, switch modes, SCR versions, and erase/discard encodings.
- Important symbols/config:
  - SD command opcodes (`SD_SEND_RELATIVE_ADDR`, `SD_SEND_IF_COND`, `SD_SWITCH_VOLTAGE`, `SD_SWITCH`, app commands, extended register accesses).
  - OCR bits: `SD_OCR_S18R`, `SD_ROCR_S18A`, `SD_OCR_2T`, `SD_OCR_XPC`, `SD_OCR_CCS`.
  - SCR version constants, bus widths, switch modes/group/access values.
  - `SD_ERASE_ARG` and `SD_DISCARD_ARG`.
- Dependencies/integration:
  - Used by SD initialization, capability negotiation, voltage switching, and switch-function logic in MMC core/host drivers.
- Risks:
  - SD and MMC share opcode numbers with different semantics in places; mixing these constants with MMC ones is an integration hazard.
- Study notes:
  - This is the SD counterpart to `mmc/mmc.h`; keep the protocol families distinct.

## `sources/bpf-next/include/linux/mmc/sd_uhs2.h`
- Purpose: SD UHS-II packet, register, and capability bit definitions for native packet encoding and device-register access.
- Important symbols/config:
  - Packet/header field macros for CCMD/DCMD/RES/DATA/MSG, source/destination/transaction IDs, message categories/codes.
  - Native command argument field definitions, response NACK/error-code bits.
  - I/O address/register map constants (`UHS2_IOADR_*`, `UHS2_DEV_CONFIG_*`, `UHS2_DEV_CMD_*`).
  - Capability/setting field masks for lanes, device addressing, app type, PHY/link versions, FCU count, block length, speed range, dormant/hibernate, preset, interrupts, and clock range.
- Dependencies/integration:
  - Used by `mmc/core.h` UHS-II command container and `mmc/host.h` UHS-II capability/control flows.
- Risks:
  - This is wire/register-level protocol encoding; bit-position mistakes are easy and hard to debug.
  - Several macros have similar names for caps vs settings; callers must distinguish read-only capability registers from programmed setting fields.
- Study notes:
  - Treat as a hardware/protocol register map reference, not as policy logic.

## `sources/bpf-next/include/linux/mmc/sdio.h`
- Purpose: SDIO protocol constants for commands, R4/R5 status, CCCR/FBR register definitions, and bus/speed capability bits.
- Important symbols/config:
  - SDIO command opcodes: `SD_IO_SEND_OP_COND`, `SD_IO_RW_DIRECT`, `SD_IO_RW_EXTENDED`.
  - R4 capability/status bits and R5 error/state bits.
  - CCCR register offsets and fields for bus width, interrupt enable/pending, suspend/resume, power, speed/UHS, drive strength, and async interrupt support.
  - FBR register offsets/fields for per-function standard interface, power, CIS/CSA, and block size.
- Dependencies/integration:
  - Consumed by SDIO core and function drivers implementing register IO and feature negotiation.
- Risks:
  - RW_DIRECT/RW_EXTENDED argument formats are described only in comments here; callers must encode correctly.
  - CCCR vs FBR address spaces are easy to conflate.
- Study notes:
  - Pair with `sdio_func.h`: this file gives the register vocabulary, `sdio_func.h` gives the driver-facing API.

## `sources/bpf-next/include/linux/mmc/sdio_func.h`
- Purpose: SDIO function-device object model, driver registration API, and function-level IO helpers.
- Important symbols/config:
  - `struct sdio_func_tuple` stores unknown CIS tuples as a linked list with flexible payload.
  - `struct sdio_func` is the per-function device: parent card, `struct device`, IRQ handler, function number, IDs/class, block sizes, enable timeout, DMA scratch buffer, rev/info strings, tuple list, and presence state.
  - `struct sdio_driver` is the function-driver registration object with `probe/remove/shutdown`.
  - Match/registration helpers: `SDIO_DEVICE`, `SDIO_DEVICE_CLASS`, `sdio_register_driver`, `module_sdio_driver`.
  - API surface includes host claim/release, function enable/disable, block-size setup, IRQ claim/release, register and FIFO IO, F0 access, PM flag management, and retune control.
- Dependencies/integration:
  - Integrates SDIO functions with the Linux device model and module auto-binding.
  - Function drivers sit above MMC core/card objects but below subsystem clients like WLAN/BT drivers.
- Risks:
  - Most APIs require correct host claiming discipline; misuse can race ongoing bus traffic.
  - `tmpbuf` implies DMAability requirements for some transfer paths.
  - F0 access has special restrictions relative to ordinary function-space access.
- Study notes:
  - This is the main external driver-facing SDIO header; if studying subsystem layering, start here after `sdio.h`.

## `sources/bpf-next/include/linux/mmc/sdio_ids.h`
- Purpose: SDIO standard class codes and a catalog of vendor/device IDs used for driver matching.
- Important symbols/config:
  - Standard interface classes like `SDIO_CLASS_UART`, `SDIO_CLASS_WLAN`, `SDIO_CLASS_BT_*`.
  - Many `SDIO_VENDOR_ID_*` and `SDIO_DEVICE_ID_*` constants for common devices.
- Dependencies/integration:
  - Used in SDIO driver ID tables with `struct sdio_device_id`.
- Risks:
  - Pure constant table; main risk is stale or incorrect ID usage in drivers.
- Study notes:
  - This file is declarative inventory, not logic.

## `sources/bpf-next/include/linux/mmc/slot-gpio.h`
- Purpose: generic GPIO-backed card-detect/write-protect helper API for MMC hosts.
- Important symbols/config:
  - Read helpers: `mmc_gpio_get_ro()`, `mmc_gpio_get_cd()`.
  - Setup/control helpers: `mmc_gpio_set_cd_irq()`, `mmc_gpiod_request_cd()`, `mmc_gpiod_request_ro()`, `mmc_gpiod_set_cd_config()`, `mmc_gpio_set_cd_wake()`, `mmc_gpiod_request_cd_irq()`.
  - Capability checks: `mmc_host_can_gpio_cd()`, `mmc_host_can_gpio_ro()`.
- Dependencies/integration:
  - Used by host drivers that outsource card-detect/write-protect signaling to GPIOs instead of controller-native hardware.
- Risks:
  - Debounce, active-level override, IRQ wake, and config mismatches directly affect hotplug correctness.
- Study notes:
  - Thin abstraction header; implementation behavior lives elsewhere.

## `sources/bpf-next/include/linux/mmdebug.h`
- Purpose: MM-specific debug/assertion wrapper layer that enriches failures with page/VMA/MM dumps and compiles out under non-debug configs.
- Important symbols/config:
  - Dump hooks: `dump_page`, `dump_vma`, `dump_mm`, `dump_vmg`, `vma_iter_dump_tree`.
  - Under `CONFIG_DEBUG_VM`, macros such as `VM_BUG_ON_*`, `VM_WARN_ON_*`, `VM_WARN_ONCE`, `VM_WARN` emit diagnostics plus state dumps.
  - Additional config-gated helpers: `VM_WARN_ON_IRQS_ENABLED()`, `VIRTUAL_BUG_ON()`, `VM_BUG_ON_PGFLAGS()`.
- Dependencies/integration:
  - Used pervasively across MM code to assert invariants with subsystem-specific context.
- Risks:
  - In debug builds these are real BUG/WARN sites; conditions must remain side-effect free.
  - In non-debug builds many macros collapse to `BUILD_BUG_ON_INVALID`, so they are compile-time type checking only.
- Study notes:
  - Helpful for reverse-mapping failure sites in MM code; the macro flavor usually indicates the object expected to be dumped.

## `sources/bpf-next/include/linux/mmiotrace.h`
- Purpose: interface for kernel MMIO tracing/probing (`kmmio`) and trace event record formats.
- Important symbols/config:
  - `struct kmmio_probe` defines a probed MMIO region with pre/post execution handlers.
  - Registration and lifecycle: `register_kmmio_probe`, `unregister_kmmio_probe`, `kmmio_init`, `kmmio_cleanup`.
  - Under `CONFIG_MMIOTRACE`, helpers expose active state, page-fault handler hook, ioremap/iounmap trace callbacks, and trace printk support; otherwise stubs return no-op defaults.
  - Trace payload structs: `struct mmiotrace_rw` and `struct mmiotrace_map`; opcode enum `mm_io_opcode`.
  - Trace control hooks: `enable_mmiotrace`, `disable_mmiotrace`, `mmio_trace_rw`, `mmio_trace_mapping`.
- Dependencies/integration:
  - Bridges page fault handling, ioremap tracking, and trace infrastructure for observing MMIO accesses.
- Risks:
  - Probing MMIO at fault/trace level is intrusive; correctness depends on exact handler semantics and config enabling.
  - `kmmio_handler()` is invoked from fault paths, so sleeping/locking constraints are strict.
- Study notes:
  - This is specialized instrumentation infrastructure, not normal driver MMIO API.

## `sources/bpf-next/include/linux/mmu_context.h`
- Purpose: generic wrapper/defaults for architecture MMU-context switching helpers.
- Important symbols/config:
  - Includes arch-provided `asm/mmu_context.h` and `asm/mmu.h`.
  - Defines fallback aliases/stubs: `switch_mm_irqs_off`, `leave_mm()`.
  - CPU-eligibility helpers/macros: `task_cpu_possible_mask`, `task_cpu_possible`, `task_cpu_fallback_mask`, with arch override support.
  - Default helpers: `mm_untag_mask()` returns all bits valid; `arch_pgtable_dma_compat()` returns true.
- Dependencies/integration:
  - Used by scheduler/context-switching and architecture-independent MM code that needs arch hooks.
- Risks:
  - Semantics are mostly arch-defined; generic defaults are intentionally minimal and may hide important arch-specific behavior when reading only this file.
- Study notes:
  - Think of this as the portability seam between generic MM/scheduler code and architecture MMU implementations.

## `sources/bpf-next/include/linux/mmu_notifier.h`
- Purpose: primary API for MMU notifier subscriptions and interval notifiers used by secondary MMUs/devices to track CPU page-table invalidations.
- Important symbols/config:
  - `enum mmu_notifier_event` defines invalidation reasons such as unmap, clear, protection change, soft-dirty, release, migrate, and exclusive conversion.
  - `struct mmu_notifier_ops` defines classic notifier callbacks: `release`, young-bit operations, invalidate range start/end, arch secondary-TLB invalidation, and notifier object allocation/free.
  - `struct mmu_notifier` is the subscription object with hlist node, ops, owning `mm`, RCU head, and user count.
  - `struct mmu_interval_notifier_ops` plus `struct mmu_interval_notifier` implement address-range tracking with sequence-based retry and optional two-pass invalidation via `struct mmu_interval_notifier_finish`.
  - Under `CONFIG_MMU_NOTIFIER`, exposes registration/get/put APIs, invalidate helpers, range init helpers, sequence helpers (`mmu_interval_read_begin`, `mmu_interval_set_seq`, `mmu_interval_read_retry`, `mmu_interval_check_retry`), and wrappers around notifier presence checks. Non-config stubs compile everything away.
- Dependencies/integration:
  - Depends on `mm_types.h`, `mmap_lock.h`, SRCU, interval trees, and core MM invalidation paths.
  - Critical integration point for KVM, HMM/device memory migration, GPU drivers, IOMMU-like secondary page-table consumers, and any non-CPU TLB management.
- Risks:
  - Start/end invalidation pairing and blockable vs non-blocking semantics are subtle; violating them can corrupt secondary page tables or deadlock.
  - Interval notifier correctness depends on callers pairing sequence reads/retries with their own locks exactly as documented.
  - `release` semantics are strong: secondary MMUs must stop all access before pages can be reused with different cacheability.
- Study notes:
  - The long callback comments are effectively the API contract and are more important than the signatures.
  - Distinguish classic mmu notifiers from interval notifiers: the former are subscription-wide, the latter are VA-range/sequence based.

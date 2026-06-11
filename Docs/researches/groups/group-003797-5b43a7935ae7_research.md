## `sources/bpf-next/include/linux/pds/pds_adminq.h`
- Defines the PDS AdminQ/NotifyQ firmware ABI: command opcodes, event opcodes, command/completion structs, queue/LIF/client/vDPA/live-migration/fwctl payloads, and the top-level 64-byte command / 16-byte completion unions.
- Important symbols are `enum pds_core_adminq_opcode`, `enum pds_core_notifyq_opcode`, QCQ flag bits, `union pds_core_adminq_cmd`, `union pds_core_adminq_comp`, `union pds_core_notifyq_comp`, `pdsc_color_match()`, and `pdsc_adminq_post()`. The `static_assert`s make layout part of the ABI.
- Dependencies are mostly kernel endian/bitfield types/macros plus external enums/types referenced in comments or fields (`pds_core_status_code`, vif/hw-feature enums, `struct pdsc`). Several commands use DMA side buffers (`ident_pa`, `info_pa`, SGL addresses, query buffers) instead of inline payloads.
- Integration role: this is the transport contract between the PDS core driver, auxiliary clients, and device firmware. Client subdevices register via AdminQ, then proxy client-specific commands/events through wrapped payloads.
- Risks and study notes: layout is extremely fragile because many structs are `__packed` and overlaid in unions; little-endian conversion, version negotiation, color-bit handling, and SGL length/count validation are the main correctness hazards. The fwctl query/RPC area is a second protocol layered on top of AdminQ and is worth studying separately.

## `sources/bpf-next/include/linux/pds/pds_auxbus.h`
- Defines the auxiliary-bus wrapper used for PDS client devices.
- `struct pds_auxiliary_dev` embeds `struct auxiliary_device`, stores the backing VF `pci_dev`, and carries a `client_id` assigned through the PDS client-registration path.
- `pds_client_adminq_cmd()` is the key integration hook: auxiliary drivers can submit client-scoped AdminQ requests and receive typed completions.
- Dependencies are `linux/auxiliary_bus.h` plus the AdminQ unions/types from the PDS headers included elsewhere.
- Risks and study notes: `req_len` and `flags` semantics are not documented here, so callers must match the implementation exactly. This header is thin; the real behavior is in how PF/VF routing and client IDs are managed by the core driver.

## `sources/bpf-next/include/linux/pds/pds_common.h`
- Shared PDS-core definitions for driver identity, VIF device types, naming, and client/notification registration APIs.
- Important symbols are `PDS_CORE_DRV_NAME`, `enum pds_core_driver_type`, `enum pds_core_vif_types`, the device-name string macros, and the exported APIs `pdsc_register_notify()`, `pdsc_get_pf_struct()`, `pds_client_register()`, and `pds_client_unregister()`.
- Dependencies include notifier chains and opaque `struct pdsc` / `struct pci_dev` references. This header is the common glue between the core PF driver and PDS clients such as vDPA, LM, vfio, or fwctl users.
- Integration role: gives subdrivers a stable way to name themselves, discover the PF object from a VF PCI function, and obtain/release a `client_id`.
- Risk: `PDS_CORE_ADDR_MASK` uses `PDS_ADDR_LEN`, while this header defines `PDS_CORE_ADDR_LEN`; if there is no alias elsewhere, that is a typo-level build or semantic bug. The VIF type enum and string/device-name macros are also ABI-like and must stay synchronized.

## `sources/bpf-next/include/linux/pds/pds_core_if.h`
- Describes the lower-level MMIO device-command ABI used to bootstrap and manage a PDS device through BAR0 registers.
- Key content includes PCI IDs/BAR layout constants, `enum pds_core_cmd_opcode`, `enum pds_core_status_code`, driver/device identity structs, core init/reset/FW control commands, VF attribute/control commands, and the BAR register block layouts `struct pds_core_dev_cmd_regs` and `struct pds_core_dev_regs`.
- Dependencies are mostly kernel fixed-width/endian types and page-table/MMIO conventions external to this file. The static size assertions (`64`-byte command, `16`-byte completion, `2048`-byte pages) show the structures are hardware-defined.
- Integration role: this is the pre-AdminQ control plane. The driver writes `cmd`, rings `doorbell`, polls `done`, and exchanges large side-data via `data[]`. Core init wires up AdminQ and NotifyQ, after which higher-level control shifts to `pds_adminq.h`.
- Risks and study notes: command/data access must be serialized exactly as comments describe. There is duplicated device-type sizing state (`PDS_DEV_TYPE_MAX` here and in `pds_common.h`) that must stay in sync. The comments around init in/out overlays are important because command bytes and `data[]` are split across multiple structs.

## `sources/bpf-next/include/linux/pds/pds_intr.h`
- Defines the interrupt control/status register format and MMIO helpers for PDS interrupt resources.
- Important symbols are `struct pds_core_intr`, the control bits `PDS_CORE_INTR_F_UNMASK` and `PDS_CORE_INTR_F_TIMER_RESET`, the credit-encoding enum `pds_core_intr_credits_bits`, and the inline helpers for coalescing, masking, cleaning, and rearming interrupts.
- Dependencies are MMIO accessors (`ioread32`, `iowrite32`), warning macros, and the device identity values from core init that explain coalescing-unit conversion.
- Integration role: queue/event initialization code uses these helpers to program per-interrupt registers in BAR space and to acknowledge/rearm interrupt delivery after completions.
- Risks and study notes: the comments explicitly call `credits` a signed register; that makes the `cred` write path easy to misuse. Coalescing values are device-unit based, not microseconds directly. The helper behavior assumes exact register semantics, so bypassing them would be risky.

## `sources/bpf-next/include/linux/pe.h`
- Provides PE/COFF and EFI-stub constants plus C struct definitions for parsing EFI-bootable Linux kernel images and generic PE binaries.
- Important symbols include EFI stub versioning (`LINUX_EFISTUB_*`), PE/DOS magic constants, large sets of machine/section/debug/subsystem flags, and the on-disk header structs (`mz_hdr`, `pe_hdr`, `pe32_opt_hdr`, `pe32plus_opt_hdr`, `data_directory`, `section_header`, `win_certificate`, relocation enums).
- Dependencies are minimal (`linux/types.h`), which makes this a shared format header rather than an implementation file.
- Integration role: consumers can inspect kernel EFI images, verify certificates, decode section tables, and interpret architecture-specific relocation metadata.
- Risks and study notes: these structs are not marked `__packed`, so blindly casting raw file bytes is fragile on unusual ABIs or alignment-sensitive code; careful parsers should validate offsets/sizes and handle endianness explicitly. Study `pe32_opt_hdr` vs `pe32plus_opt_hdr` separately because their layouts diverge.

## `sources/bpf-next/include/linux/peci-cpu.h`
- CPU-oriented PECI helper header for Intel platforms.
- Important symbols are the VFM packing/extraction macros, `X86_VENDOR_INTEL`, the `PECI_PCS_*` command/index constants, and the higher-level read helper prototypes such as `peci_temp_read()`, `peci_pcs_read()`, `peci_pci_local_read()`, and `peci_mmio_read()`.
- Dependencies include generic kernel types and the x86 Intel family header pulled in from the arch tree.
- Integration role: higher-level PECI drivers use this to match Intel CPUs and issue standardized temperature, package-config, PCI, and MMIO reads through the generic PECI bus/device layer.
- Risks and study notes: the VFM macros are copied from x86 headers, so they must remain in sync with the canonical definitions. This header is Intel-specific even though PECI core is generic, so portability assumptions should stop here.

## `sources/bpf-next/include/linux/peci.h`
- Core PECI bus model: controller objects, endpoint devices, and request buffers.
- Important symbols are `PECI_REQUEST_MAX_BUF_SIZE`, `struct peci_controller_ops` with `xfer()`, `struct peci_controller`, `struct peci_device`, `struct peci_request`, and `devm_peci_controller_add()`.
- Dependencies are the device model, mutexes, and kernel types. `to_peci_controller()` and `to_peci_device()` provide the normal container conversions.
- Integration role: controller drivers implement `xfer`; PECI clients build `peci_request` TX/RX buffers against a `peci_device`; the core provides common lifetime and device-model plumbing.
- Risks and study notes: the 32-byte max request buffer is a hard interface limit here. `bus_lock` protects whole transfers, so latency or recursion inside controller `xfer()` implementations can become system-level contention points.

## `sources/bpf-next/include/linux/percpu-defs.h`
- Low-level declaration, section-placement, pointer, and operation macros for per-CPU data; this is the foundational layer below `linux/percpu.h`.
- Important symbols include the `DECLARE_/DEFINE_PER_CPU*` family, section-selection macros, weak-definition handling for module/alpha-like cases, pointer translation helpers (`per_cpu_ptr`, `raw_cpu_ptr`, `this_cpu_ptr`), and the size-dispatch macros that back `raw_cpu_*`, `__this_cpu_*`, and `this_cpu_*`.
- Dependencies are heavy on config state, arch `asm/percpu.h`, preemption assumptions, and architecture-provided scalar operations for 1/2/4/8-byte types.
- Integration role: almost every kernel subsystem using per-CPU variables depends on this behavior, either directly or via `linux/percpu.h`.
- Risks and study notes: DECLARE/DEFINE section mismatches are explicitly called out as dangerous. Weak-percpu mode adds non-obvious constraints on uniqueness and scope. Fast per-CPU operations are only safe with the documented preemption/interrupt rules.

## `sources/bpf-next/include/linux/percpu-refcount.h`
- Implements scalable reference counts that use per-CPU increments in the fast path and switch to atomic mode for teardown.
- Important symbols are `struct percpu_ref`, `struct percpu_ref_data`, the low-bit mode/dead flags in `percpu_count_ptr`, init flags (`PERCPU_REF_INIT_*`), and APIs such as `percpu_ref_init()`, `percpu_ref_switch_to_atomic()`, `percpu_ref_switch_to_percpu()`, `percpu_ref_kill()`, `percpu_ref_tryget_live()`, and inline get/put helpers.
- Dependencies are atomics, per-CPU operations, RCU, and allocation flags. The fast-path inline helpers rely on `__ref_is_percpu()` and precise memory-ordering comments.
- Integration role: subsystems with very hot refcount traffic can reduce contention while still providing a shutdown/release callback model.
- Risks and study notes: the teardown contract is stricter than normal `refcount_t`/`atomic_t` semantics: callers must kill before dropping the initial reference. The pointer tagging and RCU ordering are subtle; this header is worth reading with its comments before changing any lifecycle code.

## `sources/bpf-next/include/linux/percpu-rwsem.h`
- Read-mostly semaphore implementation using per-CPU reader counters and RCU synchronization.
- Important symbols are `struct percpu_rw_semaphore`, the DEFINE macros, reader APIs (`percpu_down_read*`, `percpu_up_read()`), writer prototypes, and the cleanup/guard helpers.
- Dependencies include `linux/percpu.h`, `rcuwait`, `rcu_sync`, wait queues, lockdep, and cleanup helpers.
- Integration role: allows extremely cheap reader entry/exit when the semaphore is in its fast path, while writers coordinate by blocking new readers and draining per-CPU counts.
- Risks and study notes: correctness depends on the documented preemption-disable critical sections and memory barriers. The write-side implementation is elsewhere, so this header mainly defines the contract readers must obey.

## `sources/bpf-next/include/linux/percpu.h`
- Top-level percpu allocator/configuration interface and boot-time first-chunk setup API.
- Important symbols include reserve/dynamic sizing constants, `struct pcpu_group_info`, `struct pcpu_alloc_info`, first-chunk setup helpers (`pcpu_setup_first_chunk`, `pcpu_embed_first_chunk`, `pcpu_page_first_chunk`), dynamic allocation APIs (`pcpu_alloc_noprof`, `alloc_percpu*`), and `free_percpu()`.
- Dependencies include alloc-tagging, preemption/SMP, PFN helpers, and the arch percpu layer from `asm/percpu.h`.
- Integration role: architecture init code chooses the initial percpu backing strategy; normal kernel code allocates typed dynamic percpu objects through these helpers.
- Risks and study notes: many sizing constants are config-dependent and shape boot memory layout. Reserved-vs-normal percpu allocation matters early in boot. `free_percpu()` is a dedicated deallocator and should not be substituted with slab/page frees.

## `sources/bpf-next/include/linux/percpu_counter.h`
- Approximate counter API that combines a global count with per-CPU deltas for scalable updates.
- Important symbols are `struct percpu_counter`, `percpu_counter_batch`, init/destroy functions, `percpu_counter_add_batch()`, `percpu_counter_sum()`, `percpu_counter_compare()`, limited-add helpers, and the UP fallback implementation.
- Dependencies are spinlocks, lists/hotplug support, and percpu allocation.
- Integration role: suited for high-frequency counters where exact reads are rare and bounded inaccuracy is acceptable, such as filesystem/accounting paths.
- Risks and study notes: `percpu_counter_read()` is intentionally approximate and may even be slightly negative for counters that conceptually should not be. Use `sum()` or `sum_positive()` when exactness matters, and initialize before first use.

## `sources/bpf-next/include/linux/perf/arm_pmu.h`
- Architecture-side interface for ARM PMU drivers built on the generic perf core.
- Important symbols are `ARMPMU_MAX_HWEVENTS`, PMU event flag bits, unsupported-event map initializers, `struct pmu_hw_events`, `struct arm_pmu`, probe helpers/macros, ACPI/KVM hooks, and sysfs format helpers.
- Dependencies include `linux/perf_event.h`, IRQs, platform devices, sysfs, and ARM CPU type headers.
- Integration role: concrete PMU drivers populate the `arm_pmu` callbacks for counter management, event mapping, IRQ handling, filters, and sysfs exposure, then register with perf.
- Risks and study notes: counter-count assumptions differ between 32-bit ARM and newer arm64 PMU revisions. `attr_groups` must be NULL-terminated. Per-CPU IRQ setups and `supported_cpus` masks are central to correctness.

## `sources/bpf-next/include/linux/perf/arm_pmuv3.h`
- Constant and helper header for Arm PMUv3/related PMU event spaces and register programming.
- Important symbols are the architectural and implementation-defined event IDs, PMCR/PMOVSR/EVTYPE/USERENR bitfields, exclusion filter bits, and `PMEVN_SWITCH` for indexed register selection.
- Dependencies are generic bit macros and the architecture-specific `<asm/arm_pmuv3.h>`.
- Integration role: low-level Arm PMU implementations use these definitions to encode perf events, program PMU registers, and interpret overflow/status bits.
- Risks and study notes: event IDs mix architectural PMUv3, SPE, AMU, trace, MTE, and implementation-defined ranges, so misclassification is easy. `PMEVN_SWITCH` only covers indices 0-30 and warns otherwise, which matches general event counters but not every special counter.

## `sources/bpf-next/include/linux/perf/riscv_pmu.h`
- RISC-V PMU driver interface layered on perf core.
- Important symbols are `RISCV_MAX_COUNTERS`, the SBI/legacy platform names, config flags, `struct cpu_hw_events`, `struct riscv_pmu`, and helpers like `riscv_pmu_start()`, `riscv_pmu_event_set_period()`, and SBI discovery APIs.
- Dependencies include `linux/perf_event.h`, ptrace, and IRQ support, gated by `CONFIG_RISCV_PMU`.
- Integration role: SBI-backed or legacy PMU drivers implement counter allocation, mapping, width handling, and IRQ processing through `struct riscv_pmu`; perf sees a normal `struct pmu`.
- Risks and study notes: the fixed 64-counter ceiling is only a software maximum, so implementations must mask actual hardware capabilities carefully. The snapshot shared-memory fields add extra synchronization/state-management complexity beyond simple CSR-based counters.

## `sources/bpf-next/include/linux/perf_event.h`
- Central kernel-internal perf header: defines the PMU abstraction, perf event/context objects, sampling/output helpers, scheduler hooks, AUX tracing support, guest hooks, and many config-gated stubs.
- Important symbols include `struct pmu`, `struct perf_event`, `struct hw_perf_event`, `struct perf_event_context`, `struct perf_event_pmu_context`, `struct perf_cpu_context`, `struct perf_sample_data`, PMU capability/state flags, and the large API surface for registration, scheduling, sampling, and userspace interaction.
- Dependencies are extensive: arch perf headers, RCU, locks, timers, workqueues, static keys/calls, cgroups, security, tracing, BPF, and task-scheduler integration.
- Integration role: this is the core contract between architecture PMUs, software events, tracers, the scheduler, and `perf_event_open()` userspace state.
- Risks and study notes: concurrency is the dominant complexity here: `ctx->lock` vs `ctx->mutex`, RCU lifetimes, NMI/IRQ contexts, and group scheduling semantics are all intertwined. A good study path is `struct pmu` callbacks first, then `struct perf_event`, then the context hierarchy and sample-output helpers.

## `sources/bpf-next/include/linux/perf_event_api.h`
- Thin wrapper that just includes `<linux/perf_event.h>`.
- Integration role is compatibility/convenience rather than adding new logic.
- Dependencies and risks are entirely inherited from `perf_event.h`.
- Study note: there is no separate API surface here; include analysis should point back to the main perf header.

## `sources/bpf-next/include/linux/perf_regs.h`
- Small abstraction layer for perf register capture and validation.
- Important symbols are `struct perf_regs`, `PERF_REG_EXTENDED_MASK`, and the APIs `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, and `perf_get_regs_user()`, with fallback stubs when `CONFIG_HAVE_PERF_REGS` is disabled.
- Dependencies include task-stack helpers and architecture-specific `<asm/perf_regs.h>` when available.
- Integration role: perf sampling code uses this to carry arch-neutral register snapshots for user or interrupt contexts.
- Risks and study notes: when arch support is absent, the helpers quietly degrade to zeros or `PERF_SAMPLE_REGS_ABI_NONE`; callers must validate masks and not assume register sampling exists.

## `sources/bpf-next/include/linux/personality.h`
- Tiny helper header for Linux process personalities.
- Important symbols are `personality(pers)` to strip flags down to `PER_MASK`, and `set_personality(pers)` to assign `current->personality`.
- Dependencies are the UAPI personality definitions and `current`.
- Integration role: exec/compat code can inspect or change the active process personality through these macros.
- Risks and study notes: `set_personality()` is a raw assignment macro with no validation or auxiliary state updates; any required side effects must be handled by higher-level code.

## `sources/bpf-next/include/linux/pfn.h`
- Basic PFN/physical-address conversion macros.
- Important symbols are `PFN_ALIGN`, `PFN_UP`, `PFN_DOWN`, `PFN_PHYS`, and `PHYS_PFN`.
- Dependencies are page-size/page-shift macros and `phys_addr_t`.
- Integration role: used throughout memory-management and low-level allocation code to convert between bytes, PFNs, and physical addresses.
- Risks and study notes: these are pure macros, so overflow/type-width behavior is the caller’s responsibility. Inputs must already be in the expected units.

## `sources/bpf-next/include/linux/pgalloc.h`
- Generic helpers for populating upper kernel page-table levels while performing required architecture syncs.
- Important symbols are the macro wrappers `pgd_populate_kernel()` and `p4d_populate_kernel()`.
- Dependencies include `linux/pgtable.h`, `asm/pgalloc.h`, `init_mm`, `ARCH_PAGE_TABLE_SYNC_MASK`, and `arch_sync_kernel_mappings()`.
- Integration role: callers building kernel mappings get compile-time folding over configured page-table levels plus the correct arch sync behavior.
- Risks and study notes: these are deliberately macros, not functions, so compile-time optimization is part of the design. Bypassing them can miss the conditional `arch_sync_kernel_mappings()` step.

## `sources/bpf-next/include/linux/pgalloc_tag.h`
- Page-allocation tagging support for memory allocation profiling.
- Important symbols are `page_alloc_tagging_ops`, the compressed-vs-`page_ext` storage model, `pgalloc_tag_idx`, reference/index conversion helpers, page-tag get/update/clear helpers, and folio split/swap hooks.
- Dependencies include alloc-tag infrastructure, `page_ext`, static keys, modules, and page/folio internals; the whole feature is gated by `CONFIG_MEM_ALLOC_PROFILING`.
- Integration role: records an allocation codetag for pages so page-allocator consumers can be attributed in profiling/debug tooling, with either compact page-flag storage or external `page_ext` storage.
- Risks and study notes: compressed mode rewrites packed bits in `page->flags.f` using a mask/offset and cmpxchg, so correctness depends on exact bit-budgeting. Non-profiling builds turn most APIs into no-ops, so feature checks matter when reading call sites.

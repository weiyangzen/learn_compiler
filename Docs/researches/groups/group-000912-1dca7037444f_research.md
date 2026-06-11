## `sources/bpf-next/arch/x86/events/perf_event.h`
- Purpose: central x86 perf PMU header defining event flags, constraints, per-CPU/per-core runtime state, hybrid PMU abstractions, PEBS/LBR data structures, and the external API used by Intel/AMD/Zhaoxin backends.
- Important symbols/config: `event_constraint`, `extra_reg`, `cpu_hw_events`, `x86_pmu`, `x86_hybrid_pmu`, `perf_capabilities`, PEBS/LBR enums and masks, `PMU_FL_*` feature flags, `hybrid()` access macros, and many `INTEL_*_CONSTRAINT`/`EVENT_*` construction macros. `constraint_match()` assumes “simple” event codes; header explicitly warns it does not handle extended AMD event encodings.
- Dependencies/integration: pulls in generic perf (`linux/perf_event.h`), x86 MSR/FPU/DebugStore headers, and includes `perf_event_flags.h` twice to build the enum and assert arch-flag layout. Backend `.c` files populate `x86_pmu`, event tables, sysfs attrs, and static calls declared here.
- Risks/study notes: this file encodes major scheduler/resource-sharing rules in macros and flags, so misuse is easy. Watch hybrid PMU indirection, extra shared MSRs, exclusive-counter handling, PEBS/PT mode flags, and counter-pair semantics. Good entry points for study are `cpu_hw_events`, `x86_pmu`, `x86_hybrid_pmu`, and the inline enable/disable helpers.

## `sources/bpf-next/arch/x86/events/perf_event_flags.h`
- Purpose: canonical list of architecture-specific `hw_perf_event.flags` bits for x86 perf.
- Important symbols/config: `PERF_ARCH(...)` expansions define flags such as `PEBS_LDLAT`, `EXCL`, `PEBS_CNTR`, `LARGE_PEBS`, `PEBS_VIA_PT`, `PAIR`, `TOPDOWN`, `AMD_BRS`, `ACR`, and `UNPRIVILEGED`.
- Dependencies/integration: consumed by `perf_event.h` to generate `PERF_X86_EVENT_*` enum values and compile-time assertions that the bits fit within `PERF_EVENT_FLAG_ARCH`.
- Risks/study notes: the list is part ABI/internal contract for all x86 perf backends; adding/reordering bits affects every place that inspects `event->hw.flags`.

## `sources/bpf-next/arch/x86/events/probe.c`
- Purpose: helper to probe MSR-backed PMU capabilities and toggle sysfs event-group visibility based on what the CPU/hypervisor actually exposes.
- Important symbols/config: `perf_msr_probe()` walks a `struct perf_msr[]`, optionally skips checks with `no_check`, applies per-entry `test()` and `mask`, reads MSRs with `rdmsrq_safe()`, and returns a bitmask of available entries. `not_visible()` forces hidden sysfs groups during probing.
- Dependencies/integration: used by RAPL and likely other PMU drivers that build event groups from MSR availability; depends on `probe.h` layout and sysfs `attribute_group.is_visible`.
- Risks/study notes: probing R/O MSRs is unreliable under virtualization, which the comment calls out. The function mutates `grp->is_visible`, so callers must use stable static attribute groups and understand the visibility side effect.

## `sources/bpf-next/arch/x86/events/probe.h`
- Purpose: declarations/macros supporting the MSR probe helper and simple PMU event-group construction.
- Important symbols/config: `struct perf_msr` fields are `msr`, `grp`, optional `test()`, `no_check`, and `mask`; `PMU_EVENT_GROUP()`/`__PMU_EVENT_GROUP()` build one-attribute sysfs groups around `attr_*`.
- Dependencies/integration: shared by `probe.c` and drivers such as `rapl.c`.
- Risks/study notes: `perf_msr_probe()` prototype names the boolean `no_zero` while the implementation uses `zero`; semantics are still clear from usage but worth checking when reading callers.

## `sources/bpf-next/arch/x86/events/rapl.c`
- Purpose: implements Intel/AMD RAPL energy counters as perf PMUs (`power` and optionally `power_core`) with polling-based accumulation of free-running MSR counters.
- Important symbols/config: `rapl_pmu`, `rapl_pmus`, `rapl_model`; `RAPL_EVENT_MASK`, `RAPL_CNTR_WIDTH`; event init/start/stop/read callbacks; model tables (`model_snb`, `model_spr`, `model_amd_hygon`); per-domain MSR tables via `struct perf_msr`; sysfs `events`/`format` groups; `rapl_check_hw_unit()` computes scaling and timer period.
- Dependencies/integration: depends on perf core PMU registration, topology helpers for package/die/core scoping, `perf_msr_probe()` for feature detection, and x86 MSR interfaces. Exposes counters through sysfs event descriptors and perf PMU callbacks.
- Risks/study notes: events are system-wide only, no sampling, and use 32.32 fixed-point Joule scaling. Scope handling differs by vendor. There is a visible validation oddity in the core-scope branch: it bounds `cfg` against `NR_RAPL_PKG_DOMAINS + 1` instead of the core-domain max, so that path deserves scrutiny. Also note unit quirks for HSW DRAM and SPR PSYS.

## `sources/bpf-next/arch/x86/events/utils.c`
- Purpose: decodes x86 control-flow instructions to classify branch records and map x86-specific branch classes to generic perf branch types.
- Important symbols/config: `decode_branch_type()`, `get_branch_type()`, `branch_type()`, `branch_type_fused()`, `common_branch_type()`, `branch_map[]`. Supports fused-branch recovery by scanning forward within `MAX_INSN_SIZE`.
- Dependencies/integration: uses x86 instruction decoder (`asm/insn.h`), `kernel_ip()` from perf header, user-copy helpers, and perf branch-type enums.
- Risks/study notes: classification depends on safe instruction fetch and partial decode success. Kernel “from” addresses are validated to avoid user-controlled bogus LBR IPs. Ring-transition logic post-processes decoded branches into IRQ/fault classification.

## `sources/bpf-next/arch/x86/events/zhaoxin/Makefile`
- Purpose: build rule for Zhaoxin perf PMU backend.
- Important symbols/config: always builds `core.o` into this directory’s `obj-y`.
- Dependencies/integration: tied into arch x86 perf build when this subdir is selected.
- Risks/study notes: no conditional objects here; feature gating happens in C/Kconfig, not in this make fragment.

## `sources/bpf-next/arch/x86/events/zhaoxin/core.c`
- Purpose: Zhaoxin PMU backend implementing Architectural PerfMon v2-like support, event maps, cache-event tables, IRQ handling, and fixed/general counter enable/disable logic.
- Important symbols/config: `zx_pmon_event_map`, `zxc_event_constraints`, `zxd_event_constraints`, `zxd_hw_cache_event_ids`, `zxe_hw_cache_event_ids`, `zhaoxin_pmu` function table, `zhaoxin_pmu_handle_irq()`, `zhaoxin_pmu_init()`. Uses `X86_CONFIG(...)` for synthesized stalled-cycle events.
- Dependencies/integration: plugs into the generic x86 perf core via global `x86_pmu`, `hw_cache_event_ids`, constraint iteration macros, MSR addresses from `perf_event.h`, and APIC/NMI overflow handling.
- Risks/study notes: model/family matching is manual and mutates global event maps per family. ZXC has special status-ack requirements (`enabled_ack`) and reduced event availability. Counter constraints are widened at init time by OR’ing in general counter masks and adjusting weights, so reading post-init constraints matters more than static initializers.

## `sources/bpf-next/arch/x86/hyperv/Makefile`
- Purpose: build rules for x86 Hyper-V support objects.
- Important symbols/config: base objects `hv_init.o mmu.o nested.o irqdomain.o ivm.o`; conditional `hv_apic.o` on 64-bit; VTL objects under `CONFIG_HYPERV_VTL_MODE`; crash/trampoline objects under `CONFIG_MSHV_ROOT` and `CONFIG_CRASH_DUMP`; generated header rule for `mshv-asm-offsets.h`.
- Dependencies/integration: ties assembly offset generation into build; removes `-pg` and stack protector for `hv_trampoline.o`.
- Risks/study notes: trampoline/crash objects have specific build flags because they run in constrained crash/devirtualization contexts.

## `sources/bpf-next/arch/x86/hyperv/hv_apic.c`
- Purpose: Hyper-V-specific APIC hooks for enlightened IPI delivery and APIC register access.
- Important symbols/config: `hv_apic_icr_read/write`, `hv_apic_read/write`, `hv_apic_eoi_write`, `__send_ipi_mask[_ex]`, `__send_ipi_one`, and `hv_apic_init()`. Uses Hyper-V hints `HV_X64_CLUSTER_IPI_RECOMMENDED`, `HV_X64_APIC_ACCESS_RECOMMENDED`, and `HV_X64_EX_PROCESSOR_MASKS_RECOMMENDED`.
- Dependencies/integration: patches global `apic` callbacks, uses per-CPU hypercall input buffers, VP-number translation helpers, and Hyper-V synthetic MSRs/hypercalls. Falls back to original APIC methods on unsupported cases.
- Risks/study notes: vector range checks and VP-set representability drive fallback behavior. x2APIC mode deliberately avoids Hyper-V-specific read/write/ICR accessors except EOI, because field layout differs. Lazy EOI relies on `hv_vp_assist_page`.

## `sources/bpf-next/arch/x86/hyperv/hv_crash.c`
- Purpose: root-partition crash/kdump support for devirtualizing Hyper-V during Linux or hypervisor crashes so hypervisor RAM is captured in vmcore.
- Important symbols/config: `hv_crash_enabled`, `hv_crash_ctxt`, `hv_cda`, `crash_nmi_callback()`, `hv_crash_stop_other_cpus()`, trampoline/page-table builders, `hv_root_crash_init()`, and the naked `hv_crash_c_entry()` restore path.
- Dependencies/integration: tightly coupled to Hyper-V hypercalls (`HVCALL_DISABLE_HYP_EX`, crashdump partition events), NMI handling, kexec/crash infrastructure, APIC, page-table manipulation, and companion assembly in `hv_trampoline.S`.
- Risks/study notes: extremely fragile control-flow and state assumptions. Much code runs in NMI/crash contexts or 32-bit protected-mode callbacks from Hyper-V. The data layout between C and assembly is locked by `BUILD_BUG_ON`/fixed offsets. 5-level page tables are explicitly unsupported.

## `sources/bpf-next/arch/x86/hyperv/hv_init.c`
- Purpose: main x86 Hyper-V initialization/cleanup path: hypercall page setup, VP assist pages, GHCB mapping, reenlightenment, clock/timer/APIC hooks, root crash support, and suspend/resume handling.
- Important symbols/config: global `hv_hypercall_pg`, `hv_set_hypercall_pg()`, `hv_cpu_init/die()`, reenlightenment callbacks/work, `hv_suspend/hv_resume`, `hyperv_init()`, `hyperv_cleanup()`, `hyperv_report_panic()`, `hv_is_hyperv_initialized()`, `hv_apicid_to_vp_index()`.
- Dependencies/integration: depends on `hv_common_*`, Hyper-V MSRs/hypercalls, syscore, CPU hotplug, TDX/SNP isolation helpers, PCI init hooks, timer/APIC init hooks, and root-partition logic.
- Risks/study notes: many code paths branch on root vs guest, paravisor presence, and isolation type. Hypercall page semantics differ for root partitions and TDX guests. Suspend tears down the hypercall page deliberately to avoid stale executable mappings.

## `sources/bpf-next/arch/x86/hyperv/hv_spinlock.c`
- Purpose: Hyper-V paravirtual queued spinlock integration.
- Important symbols/config: `hv_qlock_kick()`, `hv_qlock_wait()`, `hv_vcpu_is_preempted()`, `hv_init_spinlocks()`, boot param `hv_nopvspin`.
- Dependencies/integration: wires into `pv_ops_lock`, uses APIC IPIs and `HV_X64_MSR_GUEST_IDLE` to hint the hypervisor that a waiting vCPU may sleep until kicked.
- Risks/study notes: `hv_qlock_wait()` must disable interrupts around the lock-state check and guest-idle MSR read to avoid a lost-wakeup race. Hyper-V currently provides no vCPU-preempted query.

## `sources/bpf-next/arch/x86/hyperv/hv_trampoline.S`
- Purpose: low-level crash/devirtualization trampoline entered by Hyper-V in 32-bit protected mode, restoring long mode and jumping back into kernel C code.
- Important symbols/config: `hv_crash_asm32`, `hv_crash_asm64`, fixed `HV_CRASHDATA_OFFS_*` offsets into `hv_crash_tramp_data`, MSR/CR0/CR3/CR4/EFER manipulation, far jump to load a 64-bit code segment.
- Dependencies/integration: exact ABI match with `hv_crash.c` trampoline data layout and `HVCALL_DISABLE_HYP_EX` callback expectations.
- Risks/study notes: cannot use normal symbol-relative/kernel address assumptions because code is copied below 4G and executed after devirtualization in a restricted environment. Offsets must stay synchronized with C `BUILD_BUG_ON` checks.

## `sources/bpf-next/arch/x86/hyperv/hv_vtl.c`
- Purpose: Hyper-V VTL-mode support, including VTL-specific platform init, AP bring-up in VTL2, and return transitions between VTLs.
- Important symbols/config: `hv_vtl_init_platform()`, `hv_vtl_early_init()`, `hv_vtl_bringup_vcpu()`, `hv_vtl_wakeup_secondary_cpu()`, `mshv_vtl_return_call_init()`, `mshv_vtl_return_call()`, and static call `__mshv_vtl_return_hypercall`.
- Dependencies/integration: uses Hyper-V VTL hypercalls (`HVCALL_ENABLE_VP_VTL`, `HVCALL_START_VP`), boot/APIC hooks, FPU save/restore, generated assembly offsets, and `mshv_vtl_asm.S`.
- Risks/study notes: VTL mode disables or no-ops large parts of normal x86 firmware/legacy initialization. XSAVE is explicitly unsupported and causes panic if enabled. AP bring-up constructs a synthetic 64-bit CPU context instead of using the normal SIPI/real-mode path.

## `sources/bpf-next/arch/x86/hyperv/irqdomain.c`
- Purpose: Hyper-V root-partition IRQ domain/MSI mapping support using hypercalls to map PCI and IOAPIC interrupts.
- Important symbols/config: `hv_map_interrupt()`, `hv_unmap_interrupt()`, PCI helpers `hv_build_pci_dev_id()`, `hv_map_msi_interrupt()`, `hv_irq_compose_msi_msg()`, MSI-domain ops/chip, `hv_create_pci_msi_domain()`, `hv_map_ioapic_interrupt()`.
- Dependencies/integration: depends on per-CPU hypercall buffers, `cpumask_to_vpset()`, PCI MSI infrastructure, x86 vector domain, and Hyper-V device interrupt descriptors.
- Risks/study notes: retargeting is implemented by unmap/remap rather than dedicated retarget hypercalls because Hyper-V restricts changes. PCI-X bridges require extra bus-range shadow data when constructing device IDs.

## `sources/bpf-next/arch/x86/hyperv/ivm.c`
- Purpose: Hyper-V isolation-VM support spanning SNP/TDX/paravisor MSR mediation, GHCB-based hypercalls, AP startup for enlightened SNP guests, and vTOM host-visibility management.
- Important symbols/config: `union hv_ghcb`, `hv_ghcb_hypercall()`, `hv_ghcb_negotiate_protocol()`, `hv_snp_boot_ap()`, `hv_snp_hypercall()`, `hv_tdx_hypercall()`, `hv_ivm_msr_{read,write}()`, PFN region accounting (`hv_list_enc_*`), `hv_mark_gpa_visibility()`, `hv_vtom_init()`, and static keys `isolation_type_snp` / `isolation_type_tdx`.
- Dependencies/integration: ties together Hyper-V hypercalls, AMD GHCB/VMGEXIT, Intel TDX hypercalls, memory encryption APIs, x86 platform encryption hooks, IOAPIC/vTPM private MMIO handling, and kexec cleanup.
- Risks/study notes: the memory-sharing path is delicate: pages are made non-present during private/shared conversion to avoid paravisor-routed exception issues. PFN-region accounting is best-effort and warns if rollback fails. Isolation type materially changes both hypercall and MSR access paths.

## `sources/bpf-next/arch/x86/hyperv/mmu.c`
- Purpose: Hyper-V paravirtual remote TLB flush implementation.
- Important symbols/config: `fill_gva_list()`, `hyperv_flush_tlb_multi()`, `hyperv_flush_tlb_others_ex()`, `HV_TLB_FLUSH_UNIT`, and `hyperv_setup_mmu_ops()`.
- Dependencies/integration: hooks `pv_ops.mmu.flush_tlb_multi`, uses Hyper-V flush hypercalls, per-CPU input buffers, VP-number mapping, and x86 lazy-TLB state.
- Risks/study notes: chooses between basic and “_EX” hypercalls based on whether all target VPs fit in a 64-bit mask. When freed page tables are not involved, lazy CPUs may be skipped. Large ranges degrade to address-space flush hypercalls.

## `sources/bpf-next/arch/x86/hyperv/mshv-asm-offsets.c`
- Purpose: generates C-to-assembly offset constants for VTL context-switch assembly.
- Important symbols/config: `OFFSET(MSHV_VTL_CPU_CONTEXT_*, mshv_vtl_cpu_context, ...)` inside `common()`, guarded by `CONFIG_HYPERV_VTL_MODE`.
- Dependencies/integration: built into `mshv-asm-offsets.h`, consumed by `mshv_vtl_asm.S`.
- Risks/study notes: only a subset of fields is emitted; assembly and C struct layout must stay aligned.

## `sources/bpf-next/arch/x86/hyperv/mshv_vtl_asm.S`
- Purpose: noinstr assembly for switching execution between VTLs via a static-call hypercall entry.
- Important symbols/config: `__mshv_vtl_return_call`, use of generated `MSHV_VTL_CPU_CONTEXT_*` offsets, save/restore of callee-saved registers and `cr2`, and addressable reference to `__SCK____mshv_vtl_return_hypercall`.
- Dependencies/integration: called by `mshv_vtl_return_call()` in `hv_vtl.c`; the target hypercall trampoline is installed via static call init.
- Risks/study notes: comments explicitly rely on NMI handlers preserving `cr2`; instrumentation is forbidden. The function both writes guest register state into the context struct and restores host callee-saved state manually.

## `sources/bpf-next/arch/x86/hyperv/nested.c`
- Purpose: Hyper-V nested virtualization helpers for flushing guest physical mappings.
- Important symbols/config: `hyperv_flush_guest_mapping()`, `hyperv_fill_flush_guest_mapping_list()`, `hyperv_flush_guest_mapping_range()`.
- Dependencies/integration: uses Hyper-V flush guest-physical-address hypercalls and per-CPU input buffers; exports symbols for nested virtualization consumers.
- Risks/study notes: range flush helper returns `-ENOSPC` if the list exceeds `HV_MAX_FLUSH_REP_COUNT`, signaling callers to fall back to broader flushes.

## `sources/bpf-next/arch/x86/ia32/Makefile`
- Purpose: build fragment for IA32 emulation audit support.
- Important symbols/config: `audit.o` is included only when both `CONFIG_IA32_EMULATION` and `CONFIG_AUDIT` are enabled.
- Dependencies/integration: tiny config bridge between x86 compat emulation and audit subsystem.
- Risks/study notes: no extra logic; behavior is entirely configuration-driven.

## `sources/bpf-next/arch/x86/ia32/audit.c`
- Purpose: provides syscall classification tables and a classifier for 32-bit compatibility syscalls used by auditing.
- Important symbols/config: syscall-class arrays ending with `~0U`, and `ia32_classify_syscall()` mapping a handful of syscalls to `AUDITSC_*` classes, defaulting to `AUDITSC_COMPAT`.
- Dependencies/integration: consumes generated `__NR_*` numbers from `asm/unistd_32.h` and generic audit class include fragments.
- Risks/study notes: classification is intentionally sparse; most syscalls use the generic compat class.

## `sources/bpf-next/arch/x86/include/asm/GEN-for-each-reg.h`
- Purpose: macro-expansion helper listing general-purpose registers in machine order.
- Important symbols/config: `GEN(...)` invocations differ for `CONFIG_64BIT` vs 32-bit builds.
- Dependencies/integration: meant to be included by other macro-generating headers/source.
- Risks/study notes: the comment is important: consumers rely on this exact order.

## `sources/bpf-next/arch/x86/include/asm/Kbuild`
- Purpose: header-generation/build metadata for `arch/x86/include/asm`.
- Important symbols/config: `generated-y` lists generated headers like `syscalls_*`, `cpufeaturemasks.h`, `xen-hypercalls.h`; `generic-y` lists generic asm headers re-exported for x86.
- Dependencies/integration: consumed by kbuild’s header generation/install logic.
- Risks/study notes: changing these entries affects exported/generated header availability across the architecture tree.

## `sources/bpf-next/arch/x86/include/asm/acenv.h`
- Purpose: x86 ACPICA environment hooks and small asm helpers.
- Important symbols/config: `ACPI_FLUSH_CPU_CACHE()` bypasses `wbinvd()` inside VMs, global-lock wrappers/macros, and 64/32 division and shift helper asm macros.
- Dependencies/integration: included by ACPICA integration code; depends on `cpu_feature_enabled()` and `wbinvd()`.
- Risks/study notes: the virtualization-aware cache-flush bypass is policy, not just mechanics; it assumes guest sleep-state transitions cannot endanger host cache coherence.

## `sources/bpf-next/arch/x86/include/asm/acpi.h`
- Purpose: main x86 ACPI architecture header exposing globals, hooks, and arch-specific helpers.
- Important symbols/config: ACPI state globals, GSI hooks, wakeup-address helpers, MADT/processor capability helpers, root-pointer helpers, APEI attribute/reporting helpers, and many `CONFIG_ACPI`/`CONFIG_XEN_PV` conditionals.
- Dependencies/integration: ties ACPI core to x86 init, Xen, NUMA, APEI, LAPIC/IOAPIC, and processor capability reporting.
- Risks/study notes: behavior varies substantially with build config and virtualization mode. Notable special cases: Xen PV wakeup-address skip, AMD C-state limitations, and APEI always using `PAGE_KERNEL_NOENC`.

## `sources/bpf-next/arch/x86/include/asm/acrn.h`
- Purpose: x86 ACRN hypervisor CPUID and hypercall interface definitions.
- Important symbols/config: CPUID leaves/features, `acrn_cpuid_base()`, `acrn_get_tsc_khz()`, and inline `acrn_hypercall{0,1,2}()` wrappers using `vmcall` with hypercall ID passed in `r8`.
- Dependencies/integration: depends on hypervisor CPUID discovery and x86 inline asm.
- Risks/study notes: ABI detail matters: GCC cannot constrain `r8` directly, so wrappers explicitly move the hypercall ID into `r8d`.

## `sources/bpf-next/arch/x86/include/asm/agp.h`
- Purpose: x86 AGP/GART cacheability helpers.
- Important symbols/config: `map_page_into_agp`, `unmap_page_from_agp`, `flush_agp_cache()`.
- Dependencies/integration: relies on page attribute helpers and `wbinvd()`.
- Risks/study notes: the key rule is avoiding conflicting cacheability aliases for the same page; this header encodes that policy in simple macros.

## `sources/bpf-next/arch/x86/include/asm/alternative.h`
- Purpose: core x86 alternative-instruction framework for runtime patching based on CPU features, including C and assembly interfaces.
- Important symbols/config: `struct alt_instr`, `ALTERNATIVE*` macros, `LOCK_PREFIX`, `alternative_call*`, retpoline/return/call-thunk hooks, SMP alternative support, and assembler-side `altinstr_entry`/`__ALTERNATIVE`.
- Dependencies/integration: used pervasively across x86 for CPU-feature patching, SMP lock elision, call thunking, IBT/FineIBT/rethunk, and module text patching.
- Risks/study notes: this is infrastructure-heavy and layout-sensitive. The `ft_flags` packing combines CPUID bits with patch flags. Text-section bookkeeping, replacement lengths, and special sections (`.altinstructions`, `.altinstr_replacement`, `.smp_locks`) are critical to understand before modifying.

## `sources/bpf-next/arch/x86/include/asm/amd/hsmp.h`
- Purpose: thin wrapper for AMD HSMP messaging support.
- Important symbols/config: `hsmp_send_message()` declaration or `-ENODEV` stub based on `CONFIG_AMD_HSMP`.
- Dependencies/integration: includes UAPI HSMP definitions and provides a stable in-kernel call site.
- Risks/study notes: purely config-gated; callers must handle `-ENODEV`.

## `sources/bpf-next/arch/x86/include/asm/amd/ibs.h`
- Purpose: AMD IBS register/bitfield definitions and sample-buffer layout for perf/IBS tooling.
- Important symbols/config: data-source constants; unions `ibs_fetch_ctl`, `ibs_op_ctl`, `ibs_op_data`, `ibs_op_data2`, `ibs_op_data3`, `ic_ibs_extd_ctl`; `struct perf_ibs_data`.
- Dependencies/integration: depends on MSR index definitions and is designed for low-level perf/IBS code consuming raw MSR layouts.
- Risks/study notes: bitfields mirror hardware documentation closely; any mismatch becomes an ABI/decoding bug. The comments cite Fam19h documentation as the source of truth.

## `sources/bpf-next/arch/x86/include/asm/amd/nb.h`
- Purpose: declarations for AMD northbridge/GART/L3-cache topology helpers.
- Important symbols/config: `amd_nb_bus_dev_range`, `amd_l3_cache`, `amd_northbridge`, `amd_northbridge_info`, feature flags `AMD_NB_*`, and config-gated helpers such as `amd_nb_num()`, `amd_nb_has_feature()`, `node_to_amd_nb()`, `amd_gart_present()`.
- Dependencies/integration: tied to PCI, AMD node helpers, NUMA, GART flushing, and L3 subcache controls.
- Risks/study notes: `amd_gart_present()` encodes family/model policy inline; stub macros/functions differ between configured and unconfigured builds.

## `sources/bpf-next/arch/x86/include/asm/amd/node.h`
- Purpose: shared AMD node/SMN helper declarations.
- Important symbols/config: `MAX_AMD_NUM_NODES`, `AMD_NODE0_PCI_SLOT`, `amd_node_get_func()`, `amd_num_nodes()`, `amd_smn_{read,write,hsmp_rdwr}()`, and `smn_read_register()` helper for polling APIs.
- Dependencies/integration: depends on topology helpers and PCI; config-gated on `CONFIG_AMD_NODE`.
- Risks/study notes: SMN accessors return `-ENODEV` when unsupported, so callers must treat them as optional platform facilities.

## `sources/bpf-next/arch/x86/kernel/cpu/perfctr-watchdog.c`
- Purpose: tiny allocator for NMI-watchdog ownership of perf counter and event-select MSRs across x86 vendors.
- Important symbols: `perfctr_nmi_owner`, `evntsel_nmi_owner`, `nmi_perfctr_msr_to_bit()`, `nmi_evntsel_msr_to_bit()`, exported `reserve_*()` / `release_*()` APIs.
- Dependencies/integration: keys off `boot_cpu_data` vendor/family/features and MSR layout constants from perf/x86 headers; other subsystems use the exported reservation API to avoid conflicting with the NMI watchdog.
- Risks/study notes: return convention is nonstandard (`1` means success or “not managed”, `0` means already owned); unknown mappings fall back to bit `0`; bounds check uses `>` instead of `>=`, so index `NMI_MAX_COUNTER_BITS` would be out of bitmap range.

## `sources/bpf-next/arch/x86/kernel/cpu/powerflags.c`
- Purpose: string table for `/proc/cpuinfo` power-management capability names.
- Important symbols: `x86_power_flags[32]`; only early entries are initialized, others default to `NULL`.
- Dependencies/integration: consumed by `proc.c` when formatting the `power management:` line from `cpuinfo_x86.x86_power`.
- Risks/study notes: one slot is intentionally `""` so output formatting skips a label; adding/removing flags must stay aligned with CPUID bit definitions elsewhere.

## `sources/bpf-next/arch/x86/kernel/cpu/proc.c`
- Purpose: emits x86 CPU data to procfs, primarily `/proc/cpuinfo`, plus per-thread shadow-stack feature lines when configured.
- Important symbols: `show_cpuinfo()`, helpers `show_cpuinfo_core()` / `show_cpuinfo_misc()`, `cpuinfo_op`, `arch_proc_pid_thread_features()`.
- Dependencies/integration: reads `cpuinfo_x86`, feature-name tables (`x86_cap_flags`, `x86_bug_flags`, optional `x86_vmx_flags`), topology masks, `arch_freq_get_on_cpu()`, and `x86_power_flags`.
- Risks/study notes: output shape is highly ABI-like for userspace parsers; optional feature blocks are gated by config and runtime caps; power-management labels come straight from the sparse table, with unknown bits rendered as `[n]`.

## `sources/bpf-next/arch/x86/kernel/cpu/rdrand.c`
- Purpose: boot-time sanity check for `RDRAND`, with automatic disabling if behavior looks broken.
- Important symbols: `x86_init_rdrand()`, constants `SAMPLES = 8` and `MIN_CHANGE = 5`.
- Dependencies/integration: uses `rdrand_long()`, feature bits `X86_FEATURE_RDRAND` / `RDSEED`, and mutates the CPU capability set on failure.
- Risks/study notes: heuristic check is intentionally simple; it can only sample liveness/change, not statistical quality. Failure disables both `RDRAND` and `RDSEED`, so the fallback path affects all in-kernel randomness consumers that key off those caps.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/Makefile`
- Purpose: build rules for x86 `resctrl`.
- Important symbols/config: `CONFIG_X86_CPU_RESCTRL` gates `core.o`, `rdtgroup.o`, `monitor.o`, `ctrlmondata.o`; `CONFIG_X86_CPU_RESCTRL_INTEL_AET` adds `intel_aet.o`; `CONFIG_RESCTRL_FS_PSEUDO_LOCK` adds `pseudo_lock.o`.
- Dependencies/integration: `CFLAGS_pseudo_lock.o = -I$(src)` exists specifically so `define_trace.h` can recursively include the local trace header.
- Risks/study notes: this file exposes the feature split clearly: base resctrl, optional Intel AET telemetry, optional pseudo-locking.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/core.c`
- Purpose: main x86 resctrl backend: resource definition, capability discovery, domain lifecycle, hotplug handling, vendor-specific MSR programming, and `rdt=` boot-option parsing.
- Important symbols: `domain_list_lock`, per-CPU `pqr_state`, `rdt_alloc_capable`, `rdt_resources_all[]`, `resctrl_arch_online_cpu()` / `offline_cpu()`, `resctrl_cpu_detect()`, `resctrl_arch_late_init()`, `set_rdt_options()`.
- Dependencies/integration: depends on generic resctrl core APIs plus x86 CPUID/MSR helpers; builds control/monitor domains per cache/package scope; late-enables `PERF_PKG` monitoring via Intel AET in `resctrl_arch_pre_mount()`.
- Risks/study notes: concurrency is split across mutex, CPU hotplug locking, and RCU; vendor paths differ materially for CAT/MBA/SMBA; `cache_alloc_hsw_probe()` detects support by writing MSRs, so feature probing is not purely declarative.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/ctrlmondata.c`
- Purpose: applies control-schema updates to hardware domains and toggles AMD I/O allocation (`SDCIAE`) state.
- Important symbols: `resctrl_arch_update_one()`, `resctrl_arch_update_domains()`, `resctrl_arch_get_config()`, `resctrl_arch_io_alloc_enable()`.
- Dependencies/integration: works on `rdt_hw_ctrl_domain.ctrl_val[]`, batches staged configs into `msr_param`, and dispatches updates via `rdt_ctrl_update()` / `smp_call_function_any()`.
- Risks/study notes: `resctrl_arch_update_one()` only succeeds if called on a CPU in the target domain; ranged batching minimizes IPIs but assumes contiguous MSR indices; I/O allocation enable is broadcast to every CPU in every control domain.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/intel_aet.c`
- Purpose: adds package-scoped resctrl monitoring backed by Intel PMT Application Energy Telemetry MMIO regions.
- Important symbols: `struct pmt_event`, `struct event_group`, static XML-derived groups `energy_0x26696143` / `perf_0x26557651`, `intel_aet_get_events()`, `intel_aet_read_event()`, `intel_aet_mon_domain_setup()`.
- Dependencies/integration: consumes `intel_pmt_get_regions_by_feature()`, filters telemetry regions by feature name/GUID/MMIO size, then exposes them as resctrl events on `RDT_RESOURCE_PERF_PKG`; integrates with `rdt=` parsing through `intel_handle_aet_option()`.
- Risks/study notes: event-group definitions are effectively ABI copies of external XML; GUID/size mismatches disable regions; forced enable can shrink usable RMID count to the minimum region count.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/internal.h`
- Purpose: x86-private resctrl definitions shared across the backend.
- Important symbols: `rdt_hw_ctrl_domain`, `rdt_hw_l3_mon_domain`, `rdt_perf_pkg_mon_domain`, `msr_param`, `rdt_hw_resource`, CPUID bitfield unions, `l3_qos_abmc_cfg`.
- Dependencies/integration: bridges generic resctrl structs to x86-specific state via `resctrl_to_arch_*()` helpers; declares AET hooks and provides stubs when `CONFIG_X86_CPU_RESCTRL_INTEL_AET` is off.
- Risks/study notes: several fields are multiplexed between architecture-private state and generic resctrl exposure, so helper usage matters; header also codifies bit meanings for ABMC/SDCIAE and MBM counter-width rules.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/monitor.c`
- Purpose: x86 monitoring path for L3 occupancy/MBM/ABMC plus Intel AET package telemetry passthrough.
- Important symbols: SNC handling via `logical_rmid_to_physical_rmid()`, low-level reads `__rmid_read_phys()` / `__cntr_id_read()`, reset/read entry points `resctrl_arch_rmid_read()`, `resctrl_arch_cntr_read()`, `rdt_get_l3_mon_config()`, ABMC enable/config helpers.
- Dependencies/integration: talks to `IA32_QM_*` and AMD ABMC MSRs, uses `arch_mbm_state` to turn raw counters into monotonic deltas, and updates resource metadata such as `mon_scale`, `num_rmid`, `mbm_cfg_mask`, `num_mbm_cntrs`.
- Risks/study notes: SNC mode is subtle because Linux uses logical RMIDs while hardware reads package/L3-scoped physical RMIDs; MBM overflow correction depends on discovered counter width and optional correction-factor tables; `-EINVAL` reads clear saved state to avoid bogus delta accumulation.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/pseudo_lock.c`
- Purpose: pseudo-locking support layered on CAT, plus latency/residency measurement helpers.
- Important symbols: `resctrl_arch_get_prefetch_disable_bits()`, `resctrl_arch_pseudo_lock_fn()`, `resctrl_arch_measure_cycles_lat_fn()`, `measure_residency_fn()`, `resctrl_arch_measure_l2_residency()`, `resctrl_arch_measure_l3_residency()`.
- Dependencies/integration: manipulates `PQR_ASSOC`, `MSR_MISC_FEATURE_CONTROL`, raw perf counters, and tracepoints from `pseudo_lock_trace.h`; platform support is explicitly whitelisted by model.
- Risks/study notes: critical pseudo-lock loop disables interrupts and prefetchers and uses inline asm to minimize cache pollution; KASAN forces a less pure code path; residency measurement is model-specific and relies on raw event encodings.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/pseudo_lock_trace.h`
- Purpose: tracepoint definitions for pseudo-lock measurement output.
- Important symbols: `pseudo_lock_mem_latency`, `pseudo_lock_l2`, `pseudo_lock_l3`.
- Dependencies/integration: included by `pseudo_lock.c` with `CREATE_TRACE_POINTS`; `define_trace.h` requires the Makefile include-path tweak.
- Risks/study notes: tracing is the only exported observation path here, so event field names/semantics are effectively tooling-facing ABI.

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/rdtgroup.c`
- Purpose: user-interface-side x86 hooks for resctrl control/monitor configuration.
- Important symbols: static keys `rdt_enable_key`, `rdt_mon_enable_key`, `rdt_alloc_enable_key`; `resctrl_arch_sync_cpu_closid_rmid()`, mon event config read/write helpers, CDP setters/getters, `resctrl_arch_reset_all_ctrls()`.
- Dependencies/integration: updates per-CPU cached `pqr_state`, writes `L2/L3_QOS_CFG` and event-config MSRs, and cooperates with generic resctrl fs code through architecture callbacks.
- Risks/study notes: CDP enable path distinguishes per-domain versus per-CPU hardware programming; all domain walks assume CPU hotplug exclusion (`lockdep_assert_cpus_held()`); reset path rewrites every CLOSID in every control domain.

## `sources/bpf-next/arch/x86/kernel/cpu/scattered.c`
- Purpose: table-driven discovery of x86 feature bits that live in nonstandard CPUID leaves/subleaves.
- Important symbols: `struct cpuid_bit`, sorted `cpuid_bits[]`, `init_scattered_cpuid_features()`.
- Dependencies/integration: populates `cpuinfo_x86` capability bits by issuing `cpuid_count()` only for valid leaves; covers resctrl, SGX, AMD perf, topology, and other scattered features.
- Risks/study notes: table ordering by `level` is part of the contract; duplicated logical features like `X86_FEATURE_MBA` intentionally have vendor-specific entries; all later code using those caps depends on this table being correct.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/Makefile`
- Purpose: build rules for native SGX and optional KVM-facing vEPC support.
- Important symbols/config: always builds `driver.o`, `encl.o`, `ioctl.o`, `main.o`; `CONFIG_X86_SGX_KVM` adds `virt.o`.
- Dependencies/integration: shows the split between native enclave device support and virtualization support.
- Risks/study notes: useful entry point for understanding which SGX features are always present versus KVM-only.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/driver.c`
- Purpose: `/dev/sgx_enclave` misc-device front end: open/release/mmap/ioctl plumbing and SGX capability-mask initialization.
- Important symbols: `sgx_open()`, `sgx_release()`, `sgx_mmap()`, `sgx_get_unmapped_area()`, `sgx_drv_init()`, globals `sgx_attributes_reserved_mask`, `sgx_xfrm_reserved_mask`, `sgx_misc_reserved_mask`.
- Dependencies/integration: allocates `sgx_encl`, registers mmu-notifier tracking through `sgx_encl_mm_add()`, dispatches to `sgx_ioctl()`, and uses `sgx_inc_usage_count()` to serialize `EUPDATESVN`.
- Risks/study notes: init hard-requires `SGX_LC` and `SGX1` for native device exposure; release path carefully drains lingering `mm_list` entries with SRCU/mmu-notifier ordering; mappings are shared-style only because `MAP_PRIVATE` is rejected.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/driver.h`
- Purpose: small SGX driver-wide declarations.
- Important symbols: EINIT retry constants, reserved-mask globals, `sgx_ioctl()`, `sgx_drv_init()`, `sgx_provision_fops`.
- Dependencies/integration: shared by native SGX device code, ioctl handling, and main SGX init.
- Risks/study notes: the retry constants are policy, not hardware limits; all code validating sigstruct/xfrm/misc bits depends on the mask globals initialized in `driver.c`.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/encl.c`
- Purpose: core enclave memory-management implementation: EPC load/reload, backing-store interaction, VMA fault/access hooks, mm tracking, VA-slot handling, and enclave teardown.
- Important symbols: `__sgx_encl_eldu()`, `sgx_encl_load_secs()`, `sgx_encl_load_page*()`, `sgx_encl_eaug_page()`, `sgx_vma_fault()`, `sgx_encl_may_map()`, `sgx_encl_release()`, `sgx_encl_mm_add()`, `sgx_zap_enclave_ptes()`, `sgx_alloc_va_page()`, `sgx_encl_free_epc_page()`.
- Dependencies/integration: ties together shmem backing pages, ENCLS helpers, xarray page tracking, SRCU/mmu notifiers, and EPC reclaim support from `main.c`.
- Risks/study notes: lock ordering is intricate (`encl->lock`, xarray lock, mmap lock, SRCU); `desc` packs both address and reclaim/VA metadata; PCMD truncation has explicit race avoidance through `SGX_ENCL_PAGE_BEING_RECLAIMED`.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/encl.h`
- Purpose: software-defined enclave data structures and local helpers.
- Important symbols: `sgx_encl_page`, `sgx_encl_mm`, `sgx_encl`, `sgx_va_page`, `sgx_backing`, flags `SGX_ENCL_*`, and helper `sgx_encl_find()`.
- Dependencies/integration: this is the central shared contract between SGX fault handling, ioctl flows, and reclamation.
- Risks/study notes: `sgx_encl_page.desc` is overloaded with base address, VA slot offset, and reclaim flag; `vm_max_prot_bits` is the kernel’s build-time permission ceiling used by mmap/mprotect validation.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/encls.h`
- Purpose: inline-asm wrappers for privileged ENCLS leaves with kernel fault decoding.
- Important symbols: `ENCLS_TRAPNR`, `ENCLS_WARN`, `encls_faulted()`, `encls_failed()`, macro families `__encls_ret_N` / `__encls_N`, and wrappers like `__ecreate()`, `__eadd()`, `__einit()`, `__eldu()`, `__ewb()`, `__emodpr()`, `__eaug()`.
- Dependencies/integration: used everywhere SGX code enters hardware; exception tables convert faults into encoded return values instead of crashing the kernel.
- Risks/study notes: register constraints and fault semantics are part of the ABI here; some leaves return SGX status codes, others only fault-or-succeed, and callers must use the right helper and error test.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/ioctl.c`
- Purpose: implements the native SGX enclave ioctl state machine: create, add pages, init, provision, and SGX2 runtime page modifications/removals.
- Important symbols: `sgx_encl_grow()/shrink()`, `sgx_ioc_enclave_create()`, `sgx_ioc_enclave_add_pages()`, `sgx_ioc_enclave_init()`, `sgx_ioc_enclave_provision()`, `sgx_ioc_enclave_restrict_permissions()`, `sgx_ioc_enclave_modify_types()`, `sgx_ioc_enclave_remove_pages()`, dispatcher `sgx_ioctl()`.
- Dependencies/integration: uses `encls.h`, EPC allocator/reclaimer, backing storage, and per-enclave mutexing; reports partial progress through userspace `count`/`result` fields.
- Risks/study notes: many operations are multi-step and intentionally partially complete on interruption; SGX2 flows release `encl->lock` to zap PTEs and then resume, so state transitions are carefully staged; `EINIT` retry logic treats `SGX_UNMASKED_EVENT` specially.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/main.c`
- Purpose: global SGX subsystem init plus EPC section discovery, page allocator, page reclaimer thread, poison handling, provision device, and `EUPDATESVN` usage counting.
- Important symbols: `sgx_epc_sections[]`, `ksgxd`, `sgx_reclaim_pages()`, `sgx_alloc_epc_page()`, `sgx_free_epc_page()`, `arch_memory_failure()`, `sgx_page_cache_init()`, `sgx_update_svn()`, `sgx_inc_usage_count()`, `sgx_init()`.
- Dependencies/integration: shared by native SGX and KVM vEPC paths; uses ENCLS helpers, NUMA-aware free lists, shmem-backed reclamation, and sysfs visibility updates for SGX-capable nodes.
- Risks/study notes: reclaim path coordinates TLB shootdown, `EBLOCK`, `EWB`, VA-slot allocation, and optional SECS eviction; poison handling is conservative and not fully proactive for async errors; first-user `EUPDATESVN` can fail with `-EAGAIN` if DRNG entropy is insufficient.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/sgx.h`
- Purpose: common SGX backend definitions and allocator API.
- Important symbols: `sgx_epc_page`, `sgx_numa_node`, `sgx_epc_section`, page flags `SGX_EPC_PAGE_RECLAIMER_TRACKED` / `SGX_EPC_PAGE_IS_FREE`, helpers `sgx_get_epc_phys_addr()` / `virt_addr()`, exported allocator/reclaimer/update functions.
- Dependencies/integration: shared across native SGX, KVM vEPC, and common EPC management.
- Risks/study notes: the header exposes the ownership model for EPC pages; `sgx_get_epc_*()` relies on array-index arithmetic over `section->pages`, so section metadata integrity matters.

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/virt.c`
- Purpose: `/dev/sgx_vepc` support for KVM plus exported helpers to execute `ECREATE`/`EINIT` on behalf of guests.
- Important symbols: `struct sgx_vepc`, fault path `__sgx_vepc_fault()` / `sgx_vepc_fault()`, cleanup flows `sgx_vepc_remove_all()` / `sgx_vepc_release()`, device init `sgx_vepc_init()`, exports `sgx_virt_ecreate()` and `sgx_virt_einit()`.
- Dependencies/integration: allocates real EPC pages from the shared SGX pool, tracks them in an xarray per virtual EPC file, and cooperates with KVM through exported symbols and the optional build target.
- Risks/study notes: SECS pages can become “zombies” across vEPC instances if children live elsewhere; guest/userspace pointers are only sanity-checked with `access_ok()`/`WARN_ON_ONCE`; `REMOVE_ALL` may need retries when child pages still pin SECS.

## `sources/bpf-next/arch/x86/kernel/cpu/topology.c`
- Purpose: early APIC/topology registration, CPU-number assignment, logical-domain queries, and hotplug bookkeeping.
- Important symbols: early per-CPU `x86_cpu_to_apicid` / `x86_cpu_to_acpiid`, `phys_cpu_present_map`, `cpuid_to_apicid[]`, `topology_register_apic()`, `topology_register_boot_apic()`, `topology_get_logical_id()`, `topology_unit_count()`, `topology_init_possible_cpus()`, hotplug helpers.
- Dependencies/integration: consumes APIC IDs from firmware/paravirt enumeration, populates domain bitmaps used by generic topology code, and enforces command-line CPU limits.
- Risks/study notes: real-BSP detection has crash-kernel heuristics and can clamp the system to one CPU; code intentionally fakes a boot APIC when APIC support is absent so higher-level topology queries still work.

## `sources/bpf-next/arch/x86/kernel/cpu/topology.h`
- Purpose: shared declarations/helpers for topology parsing.
- Important symbols: `struct topo_scan`, parser entry points, helpers `topo_shift_apicid()`, `topo_relative_domain_id()`, `topo_domain_mask()`, `topology_update_dom()`.
- Dependencies/integration: consumed by generic and AMD-specific topology parsers and relies on global `x86_topo_system` shift/size arrays.
- Risks/study notes: helpers assume domain shift tables are already initialized correctly; `topology_update_dom()` is intentionally non-propagating for CPUID fixups.

## `sources/bpf-next/arch/x86/kernel/cpu/topology_amd.c`
- Purpose: AMD/Hygon-specific topology parsing and fixups across modern and legacy CPUID/MSR sources.
- Important symbols: `parse_8000_0008()`, `parse_8000_001e()`, `parse_fam10h_node_id()`, `topoext_fixup()`, `cpu_parse_topology_amd()`, `cpu_topology_fixup_amd()`.
- Dependencies/integration: merges XTOPOLOGY leaves, `TOPOEXT`, family/model quirks, node-ID MSR data, and cache-ID setup into the generic topology scan flow.
- Risks/study notes: several paths are heuristic because older AMD/Hygon topology encoding is incomplete or firmware-disabled; Hygon has a hardcoded special case for early models; node/package/die relationships are not uniformly derivable across families.

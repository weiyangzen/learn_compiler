## `sources/bpf-next/arch/x86/kernel/cpu/feat_ctl.c`
- Purpose: initializes `MSR_IA32_FEAT_CTL` handling for VMX/SGX, including BIOS-lock interactions, kernel policy for enabling bits, and post-init CPU capability cleanup.
- Important symbols: `init_ia32_feat_ctl()` is the entry point; `nosgx()` clears `X86_FEATURE_SGX` via `early_param("nosgx", ...)`; `init_vmx_capabilities()` populates `cpuinfo_x86::vmx_capability[]` and synthetic cpufeatures when `CONFIG_X86_VMX_FEATURE_NAMES` is enabled.
- Dependencies/config: relies on MSR accessors (`rdmsrq_safe`, `wrmsrq`, `rdmsr_safe`), VMX/SGX feature bits, `CONFIG_KVM_INTEL`, `CONFIG_X86_SGX`, `CONFIG_X86_SGX_KVM`, `CONFIG_X86_VMX_FEATURE_NAMES`, and `tboot_enabled()` for TXT-aware VMX policy.
- Integration role: runs during Intel CPU init (`init_intel()` calls it) and determines whether later KVM SGX/VMX paths can exist at all; also preserves `/proc/cpuinfo` ABI by setting legacy synthetic features like `X86_FEATURE_EPT`, `X86_FEATURE_VPID`.
- Risks/study notes: code deliberately ignores BIOS-unlocked MSR contents and rewrites a minimal safe policy; VMX may be architecturally present but cleared if FEAT_CTL disables it; SGX driver support and SGX virtualization are split, so `X86_FEATURE_SGX` and `X86_FEATURE_SGX_LC` can diverge after BIOS checks.

## `sources/bpf-next/arch/x86/kernel/cpu/hygon.c`
- Purpose: Hygon vendor CPU setup, including early feature shaping, NUMA node correction, cache/TLB discovery, SVM gating, and vendor-specific mitigations/capabilities.
- Important symbols: `early_init_hygon()`, `bsp_init_hygon()`, `init_hygon()`, `cpu_detect_tlb_hygon()`, and the registered `cpu_dev hygon_cpu_dev`; `srat_detect_node()` and `nearby_node()` implement NUMA fallback heuristics.
- Dependencies/config: uses CPUID/MSR reads, `CONFIG_NUMA`, local APIC/PCI config guards, `resctrl_cpu_detect()`, `init_hygon_cacheinfo()`, and common x86 feature helpers like `set_cpu_cap()` / `clear_cpu_cap()`.
- Integration role: the `cpu_dev_register(hygon_cpu_dev)` hook plugs Hygon into generic x86 CPU identification, so BSP and per-CPU init flow dispatch into these functions.
- Risks/study notes: NUMA repair logic directly touches `__apicid_to_node[]`, so topology assumptions are explicit and fragile; SVM can be removed late via `MSR_VM_CR`; SSBD fallback depends on safe `MSR_AMD64_LS_CFG` access and only enables the alternative path if the MSR is readable.

## `sources/bpf-next/arch/x86/kernel/cpu/hypervisor.c`
- Purpose: common hypervisor detection and platform hook installation for x86 guests.
- Important symbols: static `hypervisors[]` priority-ordered table, `detect_hypervisor_vendor()`, `copy_array()`, `init_hypervisor_platform()`, exported `x86_hyper_type`, and boot param `nopv`.
- Dependencies/config: compile-time inclusion depends on `CONFIG_XEN_PV`, `CONFIG_XEN_PVHVM`, `CONFIG_KVM_GUEST`, `CONFIG_JAILHOUSE_GUEST`, `CONFIG_ACRN_GUEST`, `CONFIG_BHYVE_GUEST`; runtime depends on each backend’s `detect()` callback and `struct hypervisor_x86` layout.
- Integration role: selects one hypervisor implementation, copies its init/runtime method tables into global `x86_init.hyper` and `x86_platform.hyper`, then runs `x86_init.hyper.init_platform()`.
- Risks/study notes: selection is by highest reported priority, so overlapping detectors must coordinate carefully; `nopv` suppresses paravirt-capable entries unless they explicitly opt out via `ignore_nopv`.

## `sources/bpf-next/arch/x86/kernel/cpu/intel.c`
- Purpose: Intel vendor CPU setup covering early feature sanitization, errata workarounds, topology/TLB/cache related adjustments, TME detection, FEAT_CTL init, misc MSR feature programming, and final CPU capability shaping.
- Important symbols: `early_init_intel()`, `init_intel()`, `intel_unlock_cpuid_leafs()`, `probe_xeon_phi_r3mwait()`, `detect_tme_early()`, `init_intel_misc_features()`, `intel_detect_tlb()`, and registered `intel_cpu_dev`; large static tables include `spectre_bad_microcodes[]` and `zmm_exclusion_list[]`.
- Dependencies/config: heavy use of vendor/family/model constants, CPUID/MSR helpers, `CONFIG_X86_32` vs `CONFIG_X86_64`, `resctrl_cpu_detect()`, `init_ia32_feat_ctl()`, `intel_init_thermal()`, `split_lock_init()`, and exported misc-feature shadow state.
- Integration role: this is the main Intel per-CPU init path registered via `cpu_dev_register()`. It feeds later subsystems by setting cpufeatures/bugs such as `PREFER_YMM`, `CPUID_FAULT`, `RING3MWAIT`, `LFENCE_RDTSC`, and clearing broken ones like `PAT`, `PGE`, `REP_GOOD`, or `PSE`.
- Risks/study notes: many capabilities are overridden by BIOS-controlled MSRs, not just CPUID; early microcode version gates speculation bits and huge-page support on specific SKUs; FEAT_CTL handling is delegated to `feat_ctl.c`, so virtualization/SGX readiness is finalized late in `init_intel()` rather than by bare CPUID.

## `sources/bpf-next/arch/x86/kernel/cpu/intel_epb.c`
- Purpose: persists and exposes Intel EPB (`MSR_IA32_ENERGY_PERF_BIAS`) values across CPU hotplug and system sleep/resume, and applies a kernel-chosen default when firmware leaves EPB at `0`.
- Important symbols: per-CPU `saved_epb`, `intel_epb_save()`, `intel_epb_restore()`, sysfs attribute `energy_perf_bias`, CPUHP callbacks `intel_epb_online()` / `intel_epb_offline()`, and `intel_epb_init()`.
- Dependencies/config: requires `X86_FEATURE_EPB`; uses CPU hotplug state `CPUHP_AP_X86_INTEL_EPB_ONLINE`, `syscore` suspend/resume hooks, `rdmsrq_on_cpu()` / `wrmsrq_on_cpu()`, and CPU match table `intel_epb_normal[]` to adjust the “normal” preset on some VFMs.
- Integration role: late initcall installs lifecycle hooks so EPB is restored when CPUs reappear and exposed under each CPU device’s `power/energy_perf_bias` sysfs group.
- Risks/study notes: restore path writes raw MSR low nibble while preserving other bits; “first online” heuristic assumes firmware EPB `0` means uninitialized and rewrites it to “normal”, which is policy, not just state restoration.

## `sources/bpf-next/arch/x86/kernel/cpu/match.c`
- Purpose: generic boot-CPU matcher for `struct x86_cpu_id` tables, including vendor-specific CPU type matching and minimum-microcode helper logic.
- Important symbols: `x86_match_cpu()`, `x86_match_vendor_cpu_type()`, and `x86_match_min_microcode_rev()`.
- Dependencies/config: depends on `boot_cpu_data`, `cpu_has()`, `cpu_feature_enabled(X86_FEATURE_HYBRID_CPU)`, and topology type fields `topo.intel_type` / `topo.amd_type`; matching semantics rely on flags like `X86_CPU_ID_FLAG_ENTRY_VALID`.
- Integration role: shared utility for vendor drivers and feature modules such as EPB matching, ZMM exclusion, and other VFM/platform-specific tables.
- Risks/study notes: matching is always against `boot_cpu_data`, so the code assumes model/features are uniform enough across CPUs for consumers; hybrid CPUs intentionally match all cpu-types here, which relaxes per-type filtering.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/Makefile`
- Purpose: build wiring for x86 machine-check support objects.
- Important symbols/config: always builds `core.o severity.o genpool.o`; optional objects are controlled by `CONFIG_X86_ANCIENT_MCE`, `CONFIG_X86_MCE_INTEL`, `CONFIG_X86_MCE_AMD`, `CONFIG_X86_MCE_THRESHOLD`, `CONFIG_X86_MCE_INJECT`, `CONFIG_ACPI_APEI`, and `CONFIG_X86_MCELOG_LEGACY`.
- Integration role: expresses subsystem composition boundaries: core handling, vendor backends, thresholding, APEI bridge, legacy userspace log device, and injector.
- Risks/study notes: feature availability in `internal.h` tracks these Kconfig gates closely; reading implementation requires watching which stubs are active when corresponding objects are omitted.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/amd.c`
- Purpose: AMD/Hygon MCE backend for SMCA/legacy bank setup, threshold interrupt infrastructure, deferred-error handling, sysfs threshold devices, bank typing, filtering, and address usability logic.
- Important symbols: `mce_amd_feature_init()`, `smca_configure()`, `smca_bsp_init()`, `amd_filter_mce()`, `amd_clear_bank()`, `amd_mce_usable_address()`, `mce_threshold_create_device()` / `remove_device()`, and the SMCA metadata tables `smca_hwid_mcatypes[]`, `smca_names[]`.
- Dependencies/config: relies on `mce_flags.smca/succor/amd_threshold`, per-CPU `mce_banks_array`, APEI threshold limit via `mce_get_apei_thr_limit()`, APIC EILVT setup, SMCA MSR ranges, CPU hotplug-created `mce_device`, and sysfs/kobject APIs.
- Integration role: called from generic MCE core for vendor init, bank clearing, filter decisions, storm handling, and memory-error classification. It also populates per-CPU threshold sysfs trees under MCE devices.
- Risks/study notes: threshold sysfs uses dynamic kobjects per CPU/bank/block and can race with CPU offline; several quirks disable thresholding or filter bogus reports on specific families/models; SMCA bank naming and typing are derived from `MCA_IPID`, so unknown tuples degrade to generic names.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/apei.c`
- Purpose: bridges APEI/CPER error records with x86 MCE logging and persistent ERST storage.
- Important symbols: `apei_mce_report_mem_error()`, `apei_smca_report_x86_error()`, `apei_write_mce()`, `apei_read_mce()`, `apei_check_mce()`, `apei_clear_mce()`, and packed `struct cper_mce_record`.
- Dependencies/config: uses ACPI APEI/CPER/GHES/ERST APIs, `boot_cpu_has(X86_FEATURE_SMCA)`, MCE record prep helpers, and CPER GUID metadata constants.
- Integration role: lets corrected firmware-reported memory errors appear as synthetic MCEs; persists fatal MCEs into ERST for later retrieval, which `dev-mcelog.c` consumes on read.
- Risks/study notes: SMCA parser assumes the register array begins at `MCx_STATUS` and caps decoded registers to 15; memory-error synthesis is intentionally approximate (`status` hardcodes a fake memory-read signature) and only proceeds when physical address validation bits are present.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/core.c`
- Purpose: central x86 machine-check subsystem: record creation/logging, #MC exception path, polling path, CPU rendezvous for broadcast MCEs, panic logic, timers, sysfs/device plumbing, hotplug, suspend/resume, and boot-param policy.
- Important symbols: `do_machine_check()`, `machine_check_poll()`, `mce_prep_record*()`, `mce_log()`, `mca_bsp_init()`, `mcheck_cpu_init()`, `mcheck_init()`, `mcheck_init_device()`, `mce_disable_bank()`, `mce_notify_irq()`, and global state like `mca_cfg`, `mce_flags`, `mce_poll_banks`, `mce_banks_ce_disabled`.
- Dependencies/config: depends on vendor hooks from `internal.h`, timer/workqueue/irq_work/notifier/syscore/cpuhp/debugfs infrastructure, CMCI/APEI support, memory failure support, TDX helper, and architecture-specific entry macros (`DEFINE_IDTENTRY_MCE`, `DEFINE_FREDENTRY_MCE`).
- Integration role: orchestrates all vendor backends and userspace surfaces. Vendors contribute feature init/clear, filtering, usability tests, storm handling, and severity quirks; userspace sees sysfs machinecheck devices, optional `/dev/mcelog`, and debugfs controls.
- Risks/study notes: #MC path runs with instrumentation mostly disabled and uses carefully limited external calls; broadcast rendezvous state (`mce_callin`, `mce_executing`, `global_nwo`) is subtle and timeout-driven; corrected-error flow is split between polling, CMCI, and firmware-first exclusion, so bank ownership/state is distributed across per-CPU bitmaps and vendor code.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/dev-mcelog.c`
- Purpose: legacy `/dev/mcelog` character device and trigger helper for userspace consumption of logged MCE records.
- Important symbols: notifier `dev_mcelog_nb`, `mce_work_trigger()`, sysfs attribute `trigger`, file ops `mce_chrdev_*`, `__mce_read_apei()`, and in-memory `struct mce_log_buffer *mcelog`.
- Dependencies/config: enabled by `CONFIG_X86_MCELOG_LEGACY`; interacts with the global MCE decoder chain, optional APEI ERST record retrieval, miscdevice registration, and optional injector notifier chain for writes.
- Integration role: receives decoded/logged records from the notifier chain, stores them in a bounded userspace-visible buffer, exposes polling/read/ioctl semantics, and optionally launches a configured userspace helper.
- Risks/study notes: buffer is fixed-size and drops new entries on overflow; reads require a full-buffer-sized userspace request and clear the buffer after copy; writes are privileged and used for software/hardware injection via notifier fanout.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/genpool.c`
- Purpose: lockless allocation and queueing of `mce_hw_err` records suitable for MCE/NMI context.
- Important symbols: `mce_gen_pool_add()`, `mce_gen_pool_process()`, `mce_gen_pool_prepare_records()`, `mce_gen_pool_init()`, `is_duplicate_mce_record()`, and the `LLIST_HEAD(mce_event_llist)`.
- Dependencies/config: uses `gen_pool`, lockless linked lists, `filter_mce()`, and the decoder notifier chain.
- Integration role: decouples record capture in fragile contexts from later decoding/printing in workqueue context; `core.c` queues to it and schedules processing.
- Risks/study notes: fixed-capacity pool scales with CPU count but can still fill under storms, triggering rate-limited warnings and record loss; duplicate suppression is only done in panic preparation, not during normal processing.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/inject.c`
- Purpose: debug/testing injector for synthetic machine-check records, supporting software decode-only injection and hardware/APIC-triggered injection paths.
- Important symbols: global `i_mce`, `inj_type`, `raise_mce()`, `do_inject()`, `prepare_msrs()`, debugfs files (`status`, `misc`, `addr`, `synd`, `ipid`, `bank`, `flags`, `cpu`, `README`), notifier `inject_nb`, and NMI hook `mce_raise_notify()`.
- Dependencies/config: built by `CONFIG_X86_MCE_INJECT`; uses debugfs, notifier chain from `dev-mcelog`, APIC/NMI/IPI helpers, SMCA/MSR access, and AMD northbridge config for special bank-4 routing.
- Integration role: user writes debugfs knobs to define an MCE payload; writing `bank` validates the target and triggers injection through software logging, #MC, deferred interrupt, or threshold interrupt.
- Risks/study notes: hardware injection is platform-dependent and explicitly probed via `check_hw_inj_possible()`; some paths can panic the machine; state is shared in global `i_mce`, so injection is serialized with `mce_inject_mutex`.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/intel.c`
- Purpose: Intel/Zhaoxin MCE backend for CMCI ownership/discovery, LMCE enablement, storm threshold control, IMC extra logging, Intel-specific filtering, and usable-address checks.
- Important symbols: `intel_init_cmci()`, `cmci_discover()`, `cmci_clear()`, `cmci_rediscover()`, `intel_init_lmce()`, `mce_intel_feature_init()`, `intel_filter_mce()`, `intel_mce_usable_address()`, and CMCI threshold globals.
- Dependencies/config: depends on `mca_cfg` policy bits (`cmci_disabled`, `ignore_ce`, `bios_cmci_threshold`, `lmce_disabled`), local APIC LVTCMCI, `mce_poll_banks`, `mce_banks_ce_disabled`, storm helpers, and FEAT_CTL LMCE enablement from earlier CPU init.
- Integration role: generic MCE core calls into this file for vendor-specific setup/teardown and corrected-error interrupt handling; threshold storm logic cooperates with `threshold.c`.
- Risks/study notes: CMCI bank ownership is dynamic and coordinated through `MSR_IA32_MCx_CTL2`; storm handling raises thresholds instead of disabling CMCI to preserve prompt handling of uncorrected errors that share a bank; LMCE enablement assumes FEAT_CTL was already locked and programmed.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/internal.h`
- Purpose: private interface for the x86 MCE subsystem, including severity enums, config/state structs, vendor hooks, feature-gated stubs, and common helpers/macros.
- Important symbols: `struct mca_config`, `struct mce_vendor_flags`, `struct mce_bank`, `struct mca_storm_desc`, `mca_msr_reg()`, `mce_cmp()`, and declarations for vendor-specific helpers and optional features.
- Dependencies/config: most declarations are wrapped by `CONFIG_X86_MCE_INTEL`, `CONFIG_X86_MCE_AMD`, `CONFIG_X86_MCE_THRESHOLD`, `CONFIG_ACPI_APEI`, `CONFIG_X86_MCELOG_LEGACY`, `CONFIG_X86_ANCIENT_MCE`.
- Integration role: central contract between `core.c`, vendor backends, thresholding, APEI, legacy mcelog, and injector code.
- Risks/study notes: `mca_msr_reg()` switches transparently to SMCA MSR ranges when `X86_FEATURE_SMCA` is enabled; many consumers rely on stubbed no-op versions when features are disabled, so behavior changes materially with Kconfig.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/p5.c`
- Purpose: legacy Pentium-family-5 machine-check support.
- Important symbols: `mce_p5_enabled`, `pentium_machine_check()`, `intel_p5_mcheck_init()`.
- Dependencies/config: only meaningful when ancient MCE support is built; uses old P5-specific MSRs `MSR_IA32_P5_MC_ADDR` and `MSR_IA32_P5_MC_TYPE`.
- Integration role: selected early by `__mcheck_cpu_ancient_init()` in `core.c` instead of modern MCA handling.
- Risks/study notes: disabled by default because hardware wiring is often unreliable; handler only prints basic address/type info and taints the kernel.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/severity.c`
- Purpose: grades machine-check severity, especially for exception-path policy decisions, using Intel table-driven rules and AMD/Hygon logic.
- Important symbols: `severities[]`, `mce_severity()`, `mce_severity_amd()`, `mce_severity_intel()`, `error_context()`, `is_copy_from_user()`, and optional debugfs coverage file `severities-coverage`.
- Dependencies/config: uses `mca_cfg.ser`, vendor flags like `overflow_recov` and `succor`, exception fixup helpers, instruction decode/eval helpers, and `CONFIG_MEMORY_FAILURE` to decide whether AR recovery cases are meaningful.
- Integration role: `core.c` uses this to decide whether to panic, clear, log, or queue task work for a given bank/status during #MC or polling paths.
- Risks/study notes: Intel severity is first-match-wins across an ordered rule table, so ordering is semantic; AMD/Hygon path is much simpler and primarily gates on PCC, deferred, UC, overflow recovery, SUCCOR, and kernel context.

## `sources/bpf-next/arch/x86/kernel/cpu/mce/threshold.c`
- Purpose: common threshold-interrupt and corrected-error storm tracking support shared by Intel CMCI and AMD thresholding.
- Important symbols: `mce_save_apei_thr_limit()`, `mce_get_apei_thr_limit()`, `mce_threshold_vector`, `sysvec_threshold`, per-CPU `storm_desc`, `mce_track_storm()`, `cmci_storm_begin()`, `cmci_storm_end()`, `mce_inherit_storm()`.
- Dependencies/config: uses APIC threshold vector, per-CPU storm bookkeeping, and vendor storm callbacks `mce_intel_handle_storm()` / `mce_amd_handle_storm()`.
- Integration role: centralizes “storm” detection policy so vendor backends only need to alter thresholds or interrupt state; also carries the APEI-derived corrected-error threshold into AMD threshold setup.
- Risks/study notes: storm history is a shifting bitmask keyed to time since last observation; AMD threshold mode treats polling-bit clearing differently from Intel (`cmci_storm_end()` skips clearing `mce_poll_banks` when `amd_threshold` is active).

## `sources/bpf-next/arch/x86/kernel/cpu/mce/winchip.c`
- Purpose: legacy WinChip C6 machine-check support.
- Important symbols: `winchip_machine_check()` and `winchip_mcheck_init()`.
- Dependencies/config: ancient-MCE path only; programs `MSR_IDT_FCR1` to enable WinChip-specific machine-check signaling.
- Integration role: selected by `__mcheck_cpu_ancient_init()` for Centaur/WinChip CPUs instead of modern MCA initialization.
- Risks/study notes: implementation is minimal and CPU0-centric in logging; like `p5.c`, it exists as a separate legacy path rather than integrating with modern banked MCA code.

## `sources/bpf-next/arch/x86/kernel/cpu/microcode/Makefile`
- Purpose: build wiring for x86 microcode support.
- Important symbols/config: `core.o` is always part of `microcode-y`; `obj-$(CONFIG_MICROCODE)` builds `microcode.o`; vendor pieces are gated by `CONFIG_CPU_SUP_INTEL` and `CONFIG_CPU_SUP_AMD`.
- Integration role: expresses that microcode support is a composed object with shared core plus vendor-specific backends.
- Risks/study notes: only build topology is visible here; actual load/update policy and interfaces are outside this subset.

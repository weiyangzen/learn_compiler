## `sources/bpf-next/arch/x86/kernel/cpu/bugs.c`
- Purpose: central x86 speculative-execution mitigation orchestrator. It owns per-vulnerability `select/update/apply` flows, SPEC_CTRL/MSR state, boot-parameter parsing, task `prctl` interfaces, SMT re-evaluation, and sysfs vulnerability reporting.
- Important symbols: `x86_spec_ctrl_base`, per-CPU `x86_spec_ctrl_current`, `x86_ibpb_exit_to_user`, `x86_pred_cmd`, `x86_return_thunk`, and many `DEFINE_STATIC_KEY_*` gates such as `switch_mm_cond_ibpb`, `switch_to_cond_stibp`, `cpu_buf_idle_clear`, and `switch_vcpu_ibpb`.
- Configuration and control surface: most mitigations default from `CONFIG_MITIGATION_*` Kconfig flags and can be overridden by `early_param(...)` handlers like `mds=`, `spectre_v2=`, `retbleed=`, `l1tf=`, `spec_store_bypass_disable=`, `vmscape=`, `tsa=`, and many others.
- Dependencies: heavily tied to CPUID/bug flags from `common.c`, MSR helpers, task/thread flags, SMT state, KVM exports, unprivileged eBPF state, and capability toggles such as `setup_force_cpu_cap()` / `setup_clear_cpu_cap()`.
- Integration role: `cpu_select_mitigations()` is the key entry point called after CPU feature discovery. Ordering matters: `spectre_v2` updates feed `retbleed`, `its`, `spectre_v2_user`, `srso`, and `vmscape`; VERW-based mitigations share `verw_clear_cpu_buf_mitigation_selected`; AP bringup uses `x86_spec_ctrl_setup_ap()`.
- Runtime interfaces: `arch_prctl_spec_ctrl_set/get()` exposes per-task controls for SSB, indirect branch, and L1D flush; `arch_seccomp_spec_mitigate()` force-disables selected modes for seccomp tasks; `cpu_bugs_smt_update()` reprograms mitigation behavior when SMT topology changes.
- Risks: this file is order-sensitive and policy-heavy. A mitigation can silently override another, hardware/ucode presence changes behavior late, and some warning strings explicitly admit “vulnerable” or “ucode needed” fallback states. Per-CPU MSR caching must stay coherent with delayed writes on IBRS-capable systems.
- Study notes: read it as three layers: attack-vector policy (`should_mitigate_vuln()`), vulnerability-specific state machines, then user-visible reporting (`sysfs`/`prctl`). The Spectre v2, Retbleed, SRSO, ITS, and BHI paths form the densest dependency cluster.

## `sources/bpf-next/arch/x86/kernel/cpu/bus_lock.c`
- Purpose: implements split-lock and bus-lock detection policy, including boot parsing, MSR programming, warning/fatal/ratelimit behaviors, guest handling, and mitigation throttling.
- Important symbols: `enum split_lock_detect_state`, global `sld_state`, `msr_test_ctrl_cache`, `cpu_model_supports_sld`, `bld_ratelimit`, `sysctl_sld_mitigate`, and `buslock_sem`.
- Configuration: boot option `split_lock_detect=` accepts `off`, `warn`, `fatal`, or `ratelimit:<n>`. `CONFIG_PROC_SYSCTL` adds `/proc/sys/kernel/split_lock_mitigate` to enable the “misery factor” throttling path.
- Dependencies: uses `MSR_TEST_CTRL` and `MSR_IA32_DEBUGCTLMSR`, CPU feature bits `X86_FEATURE_SPLIT_LOCK_DETECT` / `X86_FEATURE_BUS_LOCK_DETECT`, cpuhotplug, delayed work, and KVM export `handle_guest_split_lock()`.
- Integration role: `sld_setup()` is the init entry point. `split_lock_init()` and `bus_lock_init()` then program hardware behavior based on chosen mode; trap handlers call `handle_user_split_lock()` and `handle_bus_lock()`.
- Runtime behavior: warn mode temporarily disables split-lock detection per CPU so progress can continue, then reenables it via delayed work. With mitigation enabled it also injects a 10ms sleep and serializes offenders with `buslock_sem`.
- Risks: per-core `MSR_TEST_CTRL` is treated as effectively per-CPU, and comments explicitly note races between siblings. CPU offline handling exists because delayed reenabling can migrate and otherwise leave sibling state inconsistent on HT systems.
- Study notes: distinguish `#AC` split-lock handling from `#DB` bus-lock handling. The code is as much about policy throttling and hotplug repair as about raw MSR enablement.

## `sources/bpf-next/arch/x86/kernel/cpu/cacheinfo.c`
- Purpose: enumerates cache hierarchy and shared-cache topology, fills `cacheinfo` leaves, builds shared CPU masks, and manages cache/MTRR/PAT reinitialization across boot and hotplug.
- Important symbols: per-CPU `cpu_llc_shared_map` and `cpu_l2c_shared_map`, `memory_caching_control`, `_cpuid4_info` and related CPUID leaf unions, and `cpu_cacheinfo_mask` for stop-machine coordination.
- Enumeration paths: Intel prefers CPUID leaf `0x4` with fallback to descriptor table leaf `0x2`; AMD/Hygon use `0x8000001d` when `TOPOEXT` exists and otherwise emulate CPUID4 from legacy leaves `0x80000005/06`.
- Topology logic: helpers like `get_cache_id()`, `calc_cache_topo_id()`, `cacheinfo_amd_init_llc_id()`, and `__cache_cpumap_setup()` derive LLC/L2 sharing domains from APIC IDs and leaf-sharing counts.
- Integration role: `init_*_cacheinfo()` seeds `cpu_cacheinfo->num_leaves`, `populate_cache_leaves()` fills each `struct cacheinfo`, and shared maps tie into generic `linux/cacheinfo.h` consumers. `common.c` vendor init calls into these routines.
- Cache control path: `cache_disable()` / `cache_enable()` serialize local cache-off transitions for MTRR/PAT programming, with `cache_bp_init()`, `cache_ap_online()`, and `cache_aps_init()` coordinating boot CPU, APs, suspend/resume, and CPU hotplug.
- Dependencies: CPUID helpers, topology helpers, MTRR/PAT code, stop-machine, cpuhotplug, TLB flush accounting, and optional AMD northbridge L3 metadata via `amd_init_l3_cache()`.
- Risks: shared-mask setup mixes vendor-specific and generic heuristics, so wrong CPUID sharing data can misclassify cache domains. Cache-disable logic is intentionally local-CPU only and comments admit it is not globally ideal during MTRR changes.
- Study notes: separate the file mentally into two halves: cache discovery/topology and cache-control reinitialization. The AMD legacy emulation path is the most architecture-specific portion.

## `sources/bpf-next/arch/x86/kernel/cpu/centaur.c`
- Purpose: vendor-specific init for Centaur/VIA CPUs, including feature enablement, cache initialization, MTRR emulation flags, legacy model naming, and some 32-bit-only tuning.
- Important symbols: `init_c3()`, `early_init_centaur()`, `init_centaur()`, and the registered `centaur_cpu_dev`. Hardware control uses `MSR_VIA_FCR`, `MSR_VIA_RNG`, and `MSR_IDT_FCR1`.
- Feature handling: enables ACE crypto and RNG units when CPUID/MSR says they exist but are disabled, sets `X86_FEATURE_REP_GOOD`, `X86_FEATURE_CONSTANT_TSC`, `X86_FEATURE_NONSTOP_TSC`, `X86_FEATURE_LFENCE_RDTSC`, and on 32-bit may emulate MTRRs via `X86_FEATURE_CENTAUR_MCR`.
- Dependencies: generic cache initialization via `init_intel_cacheinfo()`, IA32 feature-control init via `init_ia32_feat_ctl()`, CPUID leaf 10 for perfmon detection, and 32-bit-only legacy cache sizing via `centaur_size_cache()`.
- Integration role: registered through `cpu_dev_register()`, so `common.c` picks it during vendor identification and runs `c_early_init` / `c_init` during CPU discovery.
- Risks: much of the logic is family/model/stepping specific and conditionally compiled for 32-bit, so behavior differs substantially by kernel build. Several paths mutate hardware enable bits directly through MSRs.
- Study notes: this is a compact example of the `cpu_dev` vendor hook model. Focus on how it canonicalizes vendor quirks into generic `x86_capability` bits that the rest of the x86 code can consume.

## `sources/bpf-next/arch/x86/kernel/cpu/common.c`
- Purpose: core x86 CPU discovery and initialization hub. It handles vendor matching, CPUID probing, feature and bug bit synthesis, command-line overrides, CR4 pinning, per-CPU architectural state setup, boot/secondary CPU init, and final mitigation sequencing.
- Important globals: per-CPU `cpu_info`, exported package/core/thread count variables, `USER_PTR_MAX`, `elf_hwcap2`, `cpu_caps_cleared/set`, `this_cpu`, and the per-vendor `cpu_devs[]` registry. Security-sensitive state includes `cr4_pinned_bits` and static key `cr_pinning`.
- Feature/bug pipeline: `early_identify_cpu()` does minimal BSP discovery, `identify_cpu()` performs full canonicalization, `get_cpu_cap()` gathers raw CPUID leaves, `init_speculation_control()` normalizes vendor-specific bits, and `cpu_set_bug_bits()` derives synthetic `X86_BUG_*` flags from whitelist/blacklist tables plus `ARCH_CAPABILITIES`.
- Configuration hooks: parses early CPU options such as `clearcpuid=`, `setcpuid=`, `noxsave*`, `nousershstk`, `fred=off`, `nopcid`, `noinvpcid`, `nofsgsbase`, and `nopku`. Many options force-set or clear capability bits before later init.
- Vendor integration: `init_cpu_devs()` loads `cpu_dev_register()` entries from vendor files like `centaur.c` and `cyrix.c`; `get_cpu_vendor()` binds the detected vendor string to a `cpu_dev`, then `c_early_init`, `c_bsp_init`, `c_init`, and `c_identify` hooks run at the appropriate points.
- Runtime state setup: programs CR4-managed features (`SMEP`, `SMAP`, `UMIP`, `PKU`, `CET`, `FSGSBASE`, `LASS`), initializes syscall MSRs on x86_64, GDT/TSS/IDT/FRED state, debug registers, TLB state, getcpu/TSC_AUX metadata, and per-CPU current-task storage.
- Integration role: `arch_cpu_finalize_init()` is the main boot-CPU finalizer. It calls `identify_boot_cpu()`, `cpu_select_mitigations()`, FPU init, alternatives patching, memory encryption setup, and publishes the finalized `boot_cpu_data` into per-CPU storage. `identify_secondary_cpu()` mirrors relevant pieces for APs.
- Risks: this file is the convergence point for architecture policy, vendor quirks, and boot ordering. Subtle mistakes in feature clearing/forcing, CR4 pinning, or whitelist/blacklist tables can affect mitigation correctness, alternatives patching, or AP feature intersection.
- Study notes: read in phases: raw CPUID collection, feature normalization, bug synthesis, then hardware state enablement. The whitelist/blacklist tables and `cpu_set_bug_bits()` explain most of the mitigation decisions later consumed by `bugs.c`.

## `sources/bpf-next/arch/x86/kernel/cpu/cpu.h`
- Purpose: local interface contract for the `arch/x86/kernel/cpu/` subsystem.
- Important symbols: `struct cpu_dev` defines vendor hooks (`c_early_init`, `c_bsp_init`, `c_init`, `c_identify`, `c_detect_tlb`) and optional 32-bit legacy cache sizing/model tables. `cpu_dev_register()` places vendor descriptors into the `.x86_cpu_dev.init` section consumed by `common.c`.
- Dependencies exposed: declarations for cacheinfo init, CPUID helpers, speculation-control AP setup, SRBDS/GDS MSR updates, and the `spectre_v2_enabled` global from `bugs.c`.
- Integration role: this header is the glue between vendor-specific files (`centaur.c`, `cyrix.c`, Intel-specific code) and the common discovery/mitigation pipeline.
- Small but important helper: `spectre_v2_in_eibrs_mode()` is an inline policy check reused by mitigation code.
- Risks: changes to `struct cpu_dev` or exported declarations fan out across the full vendor-init path; this header is small but structurally central.
- Study notes: treat it as the subsystem’s vtable and shared entrypoint map.

## `sources/bpf-next/arch/x86/kernel/cpu/cpuid-deps.c`
- Purpose: enforces dependency relationships among CPUID-exposed features and propagates capability clearing through those dependency chains.
- Important symbols: `struct cpuid_dep`, the `cpuid_deps[]` table, `do_clear_cpu_cap()`, `setup_clear_cpu_cap()`, and `check_cpufeature_deps()`.
- Dependency model: features like `AVX` depend on `XSAVE`, `AVX512*` on `AVX512F/VL`, `AMX*` on `XFD/AMX_TILE`, `SHSTK` on `XSAVES`, `FRED` on `LKGS`, and `LASS` on `SMAP`. The table is used both to auto-clear derived features and to warn if an impossible combination remains enabled.
- Integration role: `common.c` calls `check_cpufeature_deps()` during CPU init and uses `setup_clear_cpu_cap()` / `clear_cpu_cap()` when parsing boot options or canonicalizing vendor features. Clearing on the boot CPU also updates `cpu_caps_cleared` so later reprobes inherit the decision.
- Dependencies: uses global feature-name tables `x86_cap_flags` / `x86_bug_flags`, `boot_cpu_data`, and `alternatives_patched` warning logic when clearing a live boot feature.
- Risks: the table is policy-critical. Missing dependencies can leave nonsensical feature combinations; overly aggressive dependencies can silently disable large instruction families. `X86_FEATURE_XMM3` appears twice in the table, which is harmless but worth noticing while auditing.
- Study notes: this file explains why `clearcpuid=` or vendor sanitization can cascade into many other disabled features.

## `sources/bpf-next/arch/x86/kernel/cpu/cpuid_0x2_table.c`
- Purpose: static decoder table for legacy Intel CPUID leaf `0x2` cache and TLB descriptors.
- Important symbols: `cpuid_0x2_table[256]` plus helper macros `CACHE_ENTRY` and `TLB_ENTRY`. Entries map descriptor bytes to cache type/size or TLB type/entry count.
- Integration role: `common.c` and `cacheinfo.c` use this table in the old Intel fallback path when deterministic cache parameters from CPUID leaf `0x4` are unavailable.
- Dependencies: relies on `struct leaf_0x2_table` and cache/TLB enum values from x86 CPUID headers plus `linux/sizes.h` for readable cache sizes.
- Risks: pure data, but correctness matters because descriptor misdecoding would skew reported cache sizes or TLB capacities on older CPUs. The table intentionally mixes cache and TLB meanings by descriptor index.
- Study notes: this is reference data, not control flow. It is most useful when following `intel_cacheinfo_0x2()` or TLB-detection logic elsewhere.

## `sources/bpf-next/arch/x86/kernel/cpu/cyrix.c`
- Purpose: vendor-specific init for Cyrix and NSC/Geode processors, including CPUID enablement on old parts, model identification through proprietary registers, cache/writeback tuning, and workaround setup.
- Important symbols: `__do_cyrix_devid()`, `check_cx686_slop()`, `set_cx86_reorder()`, `set_cx86_memwb()`, `geode_configure()`, `cyrix_identify()`, and registered `cyrix_cpu_dev` / `nsc_cpu_dev`.
- Hardware dependencies: uses Cyrix-specific CCR/DIR registers via `getCx86()`/`setCx86()`, some PCI direct config access for MediaGX companion detection, CR0 write-through/no-writeback control, and 32-bit-era quirks like `isa_dma_bridge_buggy`.
- Integration role: `cyrix_identify()` can recognize some CPUs even when CPUID is disabled and can turn CPUID on. `init_cyrix()` then translates proprietary IDs into generic feature bits such as `X86_FEATURE_CYRIX_ARR`, `X86_FEATURE_CXMMX`, `X86_FEATURE_3DNOW`, and `X86_BUG_COMA`.
- Risks: this code directly flips undocumented or vendor-private control bits and is full of family/model/stepping heuristics. Much of it is legacy-oriented and harder to validate on modern systems or virtualized environments.
- Study notes: this file is a good example of pre-standardized x86 vendor support. The most important structural idea is that it converts non-CPUID hardware knowledge into normal `cpuinfo_x86` fields and generic capability bits.

## `sources/bpf-next/arch/x86/kernel/cpu/debugfs.c`
- Purpose: exposes x86 topology and per-CPU debug state under debugfs.
- Important symbols: `cpu_debug_show()`, `dom_debug_show()`, `dfs_cpu_ops`, `dfs_dom_ops`, and `cpu_init_debugfs()`.
- Output surface: creates `topo/domains` summarizing topology-domain shifts and sizes, plus `topo/cpus/<id>` files showing online state and cached topology identifiers such as APIC IDs, package/die/core IDs, LLC/L2 IDs, AMD node IDs, and global package/thread counts.
- Dependencies: uses `arch_debugfs_dir`, `cpu_info` per-CPU storage, topology helpers like `get_topology_cpu_type_name()`, and `x86_topo_system` domain metadata.
- Integration role: strictly observational; it reflects the results produced by CPU discovery/topology code in `common.c` and `cacheinfo.c`.
- Risks: low functional risk, but values are only as accurate as upstream topology parsing and may show uninitialized state when `cpu_info.initialized` is false.
- Study notes: useful as a runtime verification aid when tracing how topology IDs derived in the CPU init path surface to user-visible diagnostics.

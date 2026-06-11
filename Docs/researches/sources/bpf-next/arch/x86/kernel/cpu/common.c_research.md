# Research: sources/bpf-next/arch/x86/kernel/cpu/common.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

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

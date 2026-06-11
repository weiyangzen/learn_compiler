# Research: sources/bpf-next/arch/arm64/kernel/cpuinfo.c

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/cpuinfo.c`
Purpose: records raw CPU register state into `struct cpuinfo_arm64`, exposes user-readable CPU info, and feeds the feature-sanitization pipeline.

Important symbols/configuration:
- Storage: per-CPU `cpu_data`, boot snapshot `boot_cpu_data`.
- Register capture: `__cpuinfo_store_cpu()`, `__cpuinfo_store_cpu_32bit()`, `cpuinfo_store_boot_cpu()`, `cpuinfo_store_cpu()`.
- Output ABI: `/proc/cpuinfo` via `cpuinfo_op` and `c_show()`.
- Sysfs per-CPU register export: `regs/identification/*` via `cpuid_cpu_online()`, `cpuinfo_regs_init()`.
- HWCAP string tables: `hwcap_str[]`, `compat_hwcap_str[]`, `compat_hwcap2_str[]`.

Dependencies:
- Uses `read_cpuid*()` helpers, timer frequency, and `system_supports_sme()` / feature predicates from `cpufeature.c`.
- Calls `init_cpu_features()` for boot CPU and `update_cpu_features()` for later CPUs.
- Reads global HWCAP state via `cpu_have_feature()` and compat HWCAP globals.

Integration role:
- Supplies the raw inputs consumed by `cpufeature.c`; also exposes the post-sanitization result to userspace through `/proc/cpuinfo` feature strings.

Risks:
- `reg_ctr` intentionally stores `read_cpuid_effective_cachetype()` rather than raw CTR_EL0; mixing raw/effective values elsewhere would create false mismatches.
- `/proc/cpuinfo` “Features” is derived from HWCAP state, not per-CPU raw registers.
- Sysfs `regs` exposure only appears for online CPUs and only after hotplug callbacks succeed.

Study notes:
- Compare `__cpuinfo_store_cpu()` fields against the `init_cpu_features()` calls in `cpufeature.c`; the file pair forms the raw-to-sanitized pipeline.
- `boot_cpu_data` is copied, not referenced, because boot CPU may later hotplug.

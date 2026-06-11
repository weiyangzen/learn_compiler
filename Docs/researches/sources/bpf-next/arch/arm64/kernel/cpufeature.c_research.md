# Research: sources/bpf-next/arch/arm64/kernel/cpufeature.c

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/cpufeature.c`
Purpose: central arm64 CPU feature registry/sanitizer. It snapshots boot CPU ID registers, derives system-wide “safe” values for heterogeneous systems, maps those to internal capabilities (`system_cpucaps`) and exported user ABI HWCAP bits (`elf_hwcap`), and gates late CPU onlining.

Important symbols/configuration:
- Register field tables: `ftr_id_*`, `ftr_ctr`, `ftr_dczid`, `ftr_mpamidr`, etc. encode per-field visibility, strictness, and safe-value policy.
- Register metadata: `arm64_ftr_regs[]`, `get_arm64_ftr_reg*()`, `init_cpu_ftr_reg()`, `update_cpu_ftr_reg()`, `read_sanitised_ftr_reg()`.
- Capability plumbing: `arm64_features[]`, `arm64_elf_hwcaps[]`, `compat_elf_hwcaps[]`, `cpucap_ptrs[]`, `update_cpu_capabilities()`, `enable_cpu_capabilities()`, `verify_local_cpu_caps()`.
- Boot/system setup stages: `init_cpu_features()`, `setup_boot_cpu_features()`, `setup_system_features()`, `setup_user_features()`.
- Config-heavy paths: `CONFIG_COMPAT`, `CONFIG_ARM64_SVE/SME/MTE/BTI/GCS/POE/PSEUDO_NMI/PTR_AUTH/KVM/HW_PERF_EVENTS/HW_AFDBM`.

Dependencies:
- Consumes per-CPU register snapshots from `cpuinfo.c`.
- Drives alternative patching and static-key decisions via cpucaps.
- Exposes sanitized register values used by KVM, userspace MRS emulation, `/proc` HWCAP consumers, and subsystems like SVE/SME/MTE/MPAM.
- Touches firmware/hypervisor-facing logic: GIC SRE, KPTI, nested virt, pKVM, MPAM, pseudo-NMI.

Integration role:
- This is the policy layer between raw hardware ID registers and the rest of the arm64 kernel. Other code should avoid raw register assumptions and query sanitized values/caps instead.

Risks:
- Table ordering is critical: `arm64_ftr_regs[]` must stay sorted for `bsearch()`, and per-register field entries must be descending/non-overlapping; `sort_ftr_regs()` only checks at boot.
- Wrong `FTR_*` policy/visibility can silently over-advertise ABI features or unnecessarily taint/park CPUs.
- 32-bit EL0 mismatch handling is complex: `allow_mismatched_32bit_el0`, `cpu_32bit_el0_mask`, sysfs exposure, and CPU hot-unplug restrictions interact.
- Late CPU verification is strict; misclassified optional/permitted capabilities can kill hotplugged CPUs or panic.

Study notes:
- Read this in layers: field tables -> `init/update/check` register flow -> cpucap matching/enablement -> HWCAP export.
- `FTR_VISIBLE` vs `user_mask` vs HWCAP generation is the key ABI boundary.
- `arm64_features[]` is effectively the arm64 feature matrix and worth indexing separately.

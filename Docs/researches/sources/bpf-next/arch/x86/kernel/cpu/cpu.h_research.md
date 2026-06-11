# Research: sources/bpf-next/arch/x86/kernel/cpu/cpu.h

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/cpu.h`
- Purpose: local interface contract for the `arch/x86/kernel/cpu/` subsystem.
- Important symbols: `struct cpu_dev` defines vendor hooks (`c_early_init`, `c_bsp_init`, `c_init`, `c_identify`, `c_detect_tlb`) and optional 32-bit legacy cache sizing/model tables. `cpu_dev_register()` places vendor descriptors into the `.x86_cpu_dev.init` section consumed by `common.c`.
- Dependencies exposed: declarations for cacheinfo init, CPUID helpers, speculation-control AP setup, SRBDS/GDS MSR updates, and the `spectre_v2_enabled` global from `bugs.c`.
- Integration role: this header is the glue between vendor-specific files (`centaur.c`, `cyrix.c`, Intel-specific code) and the common discovery/mitigation pipeline.
- Small but important helper: `spectre_v2_in_eibrs_mode()` is an inline policy check reused by mitigation code.
- Risks: changes to `struct cpu_dev` or exported declarations fan out across the full vendor-init path; this header is small but structurally central.
- Study notes: treat it as the subsystem’s vtable and shared entrypoint map.

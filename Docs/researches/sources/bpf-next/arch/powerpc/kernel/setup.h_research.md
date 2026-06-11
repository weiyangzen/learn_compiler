# Research: sources/bpf-next/arch/powerpc/kernel/setup.h

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/setup.h`
- Purpose: shared internal setup header declaring boot/setup helpers used across `setup-common.c`, `setup_32.c`, and `setup_64.c`.
- Important symbols: declarations for `initialize_cache_info()`, `irqstack_early_init()`, `check_smt_enabled()`, `setup_tlb_core_data()`, `exc_lvl_early_init()`, `emergency_stack_init()`, `ppc64_bolted_size()`, `kvm_cma_reserve()`, and TAU helpers.
- Dependencies: mostly config-guarded stubs keyed by `CONFIG_PPC32`, `CONFIG_PPC64`, `CONFIG_SMP`, `CONFIG_BOOKE`, etc.
- Integration role: keeps shared setup code from depending directly on 32/64-bit-specific compilation units.
- Risks: correctness depends on config guards matching actual implementation availability; stubs intentionally erase behavior on unsupported configs.
- Study notes: use this as the minimal interface contract between common setup sequencing and arch-width-specific implementations.

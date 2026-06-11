# Research: sources/bpf-next/arch/arm/mm/nommu.c

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/nommu.c`
- Purpose: ARM noMMU memory-init and flat-mapping helpers. It reserves vector memory, initializes trap/MPU state, provides trivial ioremap/memremap paths, and exports cache flush helpers.
- Key symbols/config: `vectors_base`, `setup_vectors_base()`, `arm_mm_memblock_reserve()`, `adjust_lowmem_bounds()`, `paging_init()`, `__arm_ioremap_*()`, `arch_memremap_wb()`. Behavior is heavily gated by `CONFIG_CPU_CP15`, `CONFIG_CPU_HIGH_VECTOR`, `CONFIG_ARM_MPU`, `CONFIG_CPU_V7M`, `CONFIG_REMAP_VECTORS_TO_RAM`, `CONFIG_PCI`.
- Dependencies/integration: Calls CP15 helpers, `memblock_*`, `early_trap_init()`, `bootmem_init()`, and PMSA-specific setup in `pmsa-v7.c` / `pmsa-v8.c`. `ioremap*()` mostly returns physical addresses directly, matching noMMU flat mappings.
- Risks/study notes: Several helpers intentionally ignore `size`/`mtype`; correctness depends on identity-like mappings and platform assumptions. Vector remap support silently degrades without security extensions, and address 0 is forcibly reserved to avoid NULL-like physical returns.

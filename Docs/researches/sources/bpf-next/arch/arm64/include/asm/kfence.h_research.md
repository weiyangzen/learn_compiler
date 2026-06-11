# Research: sources/bpf-next/arch/arm64/include/asm/kfence.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kfence.h`
- Purpose: arm64 KFENCE hooks for protecting/unprotecting guard pages and gating direct-map manipulation during early init.
- Key symbols/config: `kfence_protect_page()` flips page validity with `set_memory_valid(addr, 1, !protect)`; `arm64_kfence_can_set_direct_map()` is suppressed while `kfence_early_init` is true.
- Integration/risk/study: depends on `set_memory.h`; behavior is tiny but architecture-specific because it relies on arm64 direct-map attribute changes, and early-init timing is the main risk.

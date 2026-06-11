# Research: sources/bpf-next/arch/riscv/include/asm/cpufeature-macros.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/cpufeature-macros.h`
Defines fast inline runtime ISA-extension predicates, optionally patched by the alternatives framework via `asm goto` sequences. Dependencies are `hwcap.h` and `alternative-macros.h`; the key study note is the dual-mode behavior: alternatives-based branch patching when enabled, otherwise bitmap lookup via `__riscv_isa_extension_available()`.

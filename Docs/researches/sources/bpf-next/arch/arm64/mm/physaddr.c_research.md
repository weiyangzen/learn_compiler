# Research: sources/bpf-next/arch/arm64/mm/physaddr.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/physaddr.c`
- Purpose: debug-checked wrappers for VA<->PA conversions used by external callers.
- Important symbols/config: exported `__virt_to_phys()` and `__phys_addr_symbol()`.
- Dependencies/integration: thin wrappers over `__virt_to_phys_nodebug()` / `__pa_symbol_nodebug()` with address-class validation from arm64 memory layout macros.
- Risks/study notes: `__virt_to_phys()` warns on non-linear addresses, and `__phys_addr_symbol()` is only valid for kernel-image symbols. This file is mainly defensive instrumentation around otherwise raw conversions.

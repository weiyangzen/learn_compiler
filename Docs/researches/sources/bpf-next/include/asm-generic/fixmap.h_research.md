# Research: sources/bpf-next/include/asm-generic/fixmap.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/fixmap.h`
- Purpose: helpers for fixed compile-time virtual mappings.
- Key symbols: `__fix_to_virt`, `__virt_to_fix`, checked wrappers `fix_to_virt()`, `virt_to_fix()`, page-attribute defaults, `set_fixmap*` and offset macros.
- Dependencies/integration: depends on `FIXADDR_TOP`, fixed-address enum boundaries, page protections, and arch `__set_fixmap()`.
- Risks/study notes: address/index translation is arithmetic and ABI-sensitive; misuse trips `BUILD_BUG_ON`/`BUG_ON`, and correct page attributes are arch-dependent.

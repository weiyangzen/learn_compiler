# Research: sources/bpf-next/include/asm-generic/cmpxchg.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/cmpxchg.h`
- Purpose: generic UP-only `xchg`/`cmpxchg` framework built on interrupt exclusion.
- Key symbols/config: `__generic_xchg`, `generic_xchg`, `generic_cmpxchg_local`, `generic_cmpxchg64_local`; hard `#error` if `CONFIG_SMP`.
- Dependencies/integration: uses `linux/irqflags.h`, includes `cmpxchg-local.h`, and exposes `arch_xchg`, `arch_cmpxchg*` defaults.
- Risks/study notes: invalid on SMP by design; per-size overrides (`__xchg_u8` etc.) can replace slow fallback paths.

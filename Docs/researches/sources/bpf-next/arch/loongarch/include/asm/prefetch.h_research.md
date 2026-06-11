# Research: sources/bpf-next/arch/loongarch/include/asm/prefetch.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/prefetch.h`
- Purpose/keys: asm-only `pref_load`/`pref_store` macros wrapping `preld` when `CONFIG_CPU_HAS_PREFETCH` is enabled.
- Deps/role: used by hand-written asm hot paths.
- Risks/notes: no C API here; prefetch availability is compile-time gated, so asm callers must tolerate it compiling to nothing.

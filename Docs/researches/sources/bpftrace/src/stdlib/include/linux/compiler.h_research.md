# Research: sources/bpftrace/src/stdlib/include/linux/compiler.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/compiler.h`
- Purpose: higher-level compiler/runtime helper macros for branch prediction, optimization barriers, symbol retention, compile-time type checks, and misc code-generation control.
- Important symbols: `likely()/unlikely()` and profiling variants, `barrier()`/`barrier_data()`, `unreachable()`, `KENTRY`, `RELOC_HIDE`, `OPTIMIZER_HIDE_VAR`, `data_race()`, array/string assertion helpers, `TYPEOF_UNQUAL`, `offset_to_ptr()`, `__ADDRESSABLE*`, `__is_constexpr`, `statically_true`, `const_true`.
- Dependencies: `linux/compiler_types.h`; later includes `asm/rwonce.h`; assumes KCSAN disable/enable hooks are available in the broader include environment.
- Integration role: this is the policy layer above raw attributes, used throughout kernel-style code to control instrumentation, linker reachability, and static assertions.
- Risks/study notes: many macros have side effects or statement-expression semantics; the `if` redefinition under `CONFIG_PROFILE_ALL_BRANCHES` is especially invasive and can surprise tooling.

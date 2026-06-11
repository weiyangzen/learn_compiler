# Research: sources/bpf-next/include/linux/compiler.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/compiler.h`
Purpose: higher-level generic compiler/runtime utility header layered on `compiler_types.h`, especially for branch profiling, barriers, symbol retention, and compile-time predicates.

- Important symbols: `likely()/unlikely()` with optional ftrace branch profiling, `barrier()`, `barrier_data()`, `unreachable()`, `KENTRY()`, `OPTIMIZER_HIDE_VAR()`, `data_race()`, array/string type assertions, `TYPEOF_UNQUAL`, `offset_to_ptr()`, `__ADDRESSABLE`, `__is_constexpr`, `statically_true`, `const_true`.
- Configuration: large branching on `__KERNEL__`, `CONFIG_TRACE_BRANCH_PROFILING`, `CONFIG_PROFILE_ALL_BRANCHES`, `CONFIG_OBJTOOL`, `CONFIG_CFI`, `BUILD_VDSO`.
- Dependencies: uses compiler attribute/type helpers plus ftrace/KCSAN/context-analysis hooks and `asm/rwonce.h`.
- Integration role: common utility layer used nearly everywhere in kernel C code for low-level optimization and tooling coordination.
- Risks: several macros deliberately affect instrumentation and analysis state (`data_race`, branch profiling, unreachable handling). Misuse can hide races or mislead tooling.
- Study notes: `likely()` is not always a pure branch hint here; under tracing configs it updates per-site profiling metadata in special sections.

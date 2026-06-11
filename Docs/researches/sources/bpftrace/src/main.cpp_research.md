# Research: sources/bpftrace/src/main.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/main.cpp`
- Purpose: CLI entrypoint covering argument parsing, environment-sensitive setup, AST/pass pipeline assembly, formatting/listing/info modes, codegen, and runtime execution.
- Important symbols/config: `Args` aggregates CLI state; `parse_args()` handles modes/options including `--mode`, `--debuginfo`, `--aot`, `--traceable-functions`; `CreateDynamicPasses()`/`CreateAotPasses()` define pass subsets; `extra_flags()` discovers kernel header flags plus user include directives.
- Dependencies: libbpf, many AST passes, `BPFtrace`, `ProbeMatcher`, symbol info providers, lockdown detection, temp-file helper, output buffering enum, environment/config helpers.
- Integration role: orchestration layer joining frontend parse/semantic passes, backend codegen/linking, and runtime loader/runner.
- Risks: `enforce_infinite_rlimit_memlock()` logs `std::strerror(err)` where `err` is `setrlimit`’s return code, not `errno`; warning text can therefore be misleading. `parse_args()` exits directly from many branches, so it is not library-friendly. Colorization auto-detection requires both stdout and stderr to be TTYs.
- Study notes: listing without a program bypasses AST creation; format mode parses only and writes atomically via temp file + rename; debug stages can inject AST/IR/ASM dumps into the pass manager.

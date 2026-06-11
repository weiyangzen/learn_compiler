# Research: sources/bpftrace/src/bpftrace.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/bpftrace.h`
- Purpose: declares the top-level `BPFtrace` state object and public runtime API used by parsing/codegen/execution phases.
- Important symbols/configuration: globals `bt_debug`, `bt_quiet`, `bt_verbose`, `dry_run`; `DebugStage`; `BPFtrace` members for resources, bytecode, BTF/features, config, symbols, child/proc monitors, attached probes, pcap writers, buffer state, and signal flags.
- Dependencies/integration: inherits `ast::State<"bpftrace">`; depends on AST passes, bytecode/program abstractions, BTF, symbol managers, output, probe matcher, proc helpers, and result/error utilities. This header defines the shared state surface passed throughout the compiler/runtime pipeline.
- Risks: large mutable state surface means many subsystems couple through `BPFtrace`; lifetime-sensitive members include ring/perf buffers, child processes, and cached DWARF objects.
- Study notes: `pid()` only reflects `procmon_`, not `child_`; `get_buffer_pages()` semantics are documented inline; several methods are virtual specifically for testability/mocking (`add_probe`, `attach_probe`, `resolve_uname`, `resume_tracee`, `get_pidns_self_stat`).

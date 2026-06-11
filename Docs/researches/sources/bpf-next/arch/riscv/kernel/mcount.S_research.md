# Research: sources/bpf-next/arch/riscv/kernel/mcount.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/mcount.S`
- Purpose: static ftrace `_mcount` stubs and function graph return trampoline when dynamic ftrace is not in use.
- Important symbols: `ftrace_stub`, `_mcount`, `return_to_handler`, optional `ftrace_stub_graph`.
- Dependencies: generic ftrace globals, frame-pointer conventions, `prepare_ftrace_return()`.
- Integration role: compiler-inserted function tracing entry point for non-dynamic configurations and function graph return interception.
- Risks: function graph logic assumes frame-pointer based return-address discovery; comments note psABI complications for varargs and explain the fallback test.
- Study notes: under `CONFIG_DYNAMIC_FTRACE`, `_mcount` is aliased to `ftrace_stub`.

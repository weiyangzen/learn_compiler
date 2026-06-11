# Research: sources/binutils-gdb/gdb/bpf-tdep.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/bpf-tdep.c`
- Purpose: early target-dependent support for BPF/eBPF registers, simple return-value handling, breakpoints, and gdbarch registration.
- Important symbols: `enum bpf_regnum`, register name/type callbacks, `bpf_frame_unwind`, `bpf_sw_breakpoint_from_kind`, `bpf_return_value`, `bpf_gdbarch_init`, and the `set/show debug bpf` command.
- Dependencies: frame/unwind infrastructure, target/disassembly APIs, DWARF register mapping, OSABI hooks, and breakpoint/call-dummy machinery.
- Integration role: baseline architecture plugin allowing GDB to reason about BPF register files and stop points.
- Risks: multiple major stubs remain: `bpf_skip_prologue` does nothing useful, frame unwinding always stops at outermost, and `bpf_push_dummy_call` is unimplemented. Debug logging in `bpf_skip_prologue`/`bpf_push_dummy_call` is unconditional to `gdb_stdlog`, not gated by `bpf_debug_flag`.
- Study notes: this file is more scaffold than finished ABI support; breakpoint encoding and return-value conventions are the only clearly complete pieces.

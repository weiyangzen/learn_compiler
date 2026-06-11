# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_compiler.h

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_compiler.h`
Compiler abstraction header for loop unroll pragmas across Clang/GCC: `__pragma_loop_unroll`, `_count`, `_full`, `_no_unroll`. Integration role is source-compatibility for tests sensitive to generated loops; risk is entirely toolchain-behavior drift.

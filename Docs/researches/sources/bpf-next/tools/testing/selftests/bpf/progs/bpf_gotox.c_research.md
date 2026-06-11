# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_gotox.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_gotox.c`
Compiler/verifier testbed for indirect jumps (`gotox`) and switch lowering, gated by `__BPF_FEATURE_GOTOX` and exposing many syscall/fentry programs (`one_switch`, `big_jump_table`, `one_map_two_jumps`, etc.). Role is binary-tooling coverage for jump-table maps, section offsets, and transformed instruction arrays; if the feature is absent, dummy stubs preserve skeleton shape.

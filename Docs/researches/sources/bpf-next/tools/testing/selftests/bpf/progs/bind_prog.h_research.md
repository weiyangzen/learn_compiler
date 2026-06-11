# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bind_prog.h

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bind_prog.h`
Endian-sensitive helper macros `load_byte` and `load_word` used by bind tests to reconstruct scalar values from narrow loads. It has no runtime behavior on its own; its role is verifier/codegen coverage, with portability risk concentrated in compiler `__BYTE_ORDER__` expectations.

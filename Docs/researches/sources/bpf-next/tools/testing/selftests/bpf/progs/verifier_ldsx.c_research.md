# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ldsx.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ldsx.c`
Architecture- and compiler-gated test suite for signed-load (`LDSX`) instructions on stack, context, and BPF arena memory. Important symbols are `arena`, the `#if` gate requiring supported targets and clang 18+, the stack sign-extension tests (`ldsx_s8/s16/s32`), invalid context-load cases, and arena-specific JIT/disassembly assertions using `bpf_arena_alloc_pages()` and `addr_space_cast`. Integration role is combined verifier and JIT coverage for new signed-load encodings; risks are target-specific codegen differences and address-space handling bugs in arena accesses.

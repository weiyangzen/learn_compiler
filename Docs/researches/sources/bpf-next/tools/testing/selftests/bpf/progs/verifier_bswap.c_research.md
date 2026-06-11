# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bswap.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bswap.c`
- Purpose: covers byte-swap ALU ops (`bswap16/32/64`, `be*`, `le*`) and verifier range propagation through them.
- Important symbols/config: architecture/clang gate at top; direct value tests `bswap_16/32/64`; macro `BSWAP_RANGE_TEST` generates log-based range proofs; `bswap_reset_reg_id()` checks that endian conversion resets the register ID enough to avoid reusing pointer-like reasoning.
- Dependencies/integration: uses `bpf_get_prandom_u32` and `bpf_ktime_get_ns`; tests rely on verifier log strings and on arch/JIT support for CPUv4 instructions.
- Risks/study notes: dual purpose file: runtime semantics of swap ops and abstract-interpretation precision. The fallback `dummy_test()` shows these tests are toolchain/JIT capability sensitive.

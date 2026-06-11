# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/loop3.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop3.c`
Purpose: extreme do-while loop using a volatile 64-bit counter up to `0x100000000ULL`. It accumulates `PT_REGS_RC(ctx)` every iteration. Study note: this is not about useful runtime behavior; it is about verifier handling of very large loop bounds and volatile state.

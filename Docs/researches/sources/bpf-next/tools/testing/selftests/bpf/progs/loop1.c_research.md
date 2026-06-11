# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/loop1.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop1.c`
Purpose: classic nested bounded-loop verifier stress. It runs a triangular double loop, reading `PT_REGS_RC(ctx)` on odd outer iterations, and accumulates `sum += i * m`. Study note: the control flow is simple; the value is in the nested-loop shape.

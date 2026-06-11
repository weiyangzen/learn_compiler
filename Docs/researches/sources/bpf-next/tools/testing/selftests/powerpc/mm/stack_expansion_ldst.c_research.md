# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/stack_expansion_ldst.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/stack_expansion_ldst.c`
Recursively consumes stack to a chosen depth, then performs a load or store at a computed address near the stack top to test whether hardware access expands the stack or SIGSEGVs past `RLIMIT_STACK`. Key pieces are `consume_stack()`, `/proc/self/maps` parsing for `[stack]`, and per-case child isolation; the study note is that this intentionally disables stack protector and uses recursion shape to force real stack growth behavior.

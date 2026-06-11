# Research: sources/bpf-next/tools/testing/radix-tree/tag_check.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/tag_check.c`
Purpose: broad tag-behavior test suite covering simple set/clear, tree extension/contraction, gang lookup, leak checks, and randomized tag thrashing. Key symbols are `simple_checks()`, `extend_checks()`, `contract_checks()`, `thrash_tags()`, `gang_check()`, and `tag_check()`, all built on helpers from `test.h`. Integration role: acts as the main semantic verifier for tag propagation and consistency across many mutation patterns; risks are large randomized state space, expensive full-array validation, and dependence on `verify_tag_consistency()` reaching into node internals. Study note: `thrash_state` is the reference model, with `NODE_ABSENT/PRESENT/TAGGED` mirroring expected tree state for every index.

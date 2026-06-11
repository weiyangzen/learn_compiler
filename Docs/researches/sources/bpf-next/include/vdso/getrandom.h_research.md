# Research: sources/bpf-next/include/vdso/getrandom.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/getrandom.h`
Purpose: state layout and prototypes for vDSO `getrandom()`, including a ChaCha20 batch buffer and architecture hook. Key symbols are `vgetrandom_state` and `__arch_chacha20_blocks_nostack`; risk is security-sensitive state handling, especially reentrancy and fork/stack-leak considerations called out in comments.

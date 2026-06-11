# Research: sources/bpf-next/arch/alpha/include/uapi/asm/fcntl.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/fcntl.h`
Purpose: Alpha-specific open/fcntl flag definitions and values. Key symbols: `O_*`, `__O_SYNC`, `F_*` lock/cmd values. Role: userspace ABI for file-opening and locking flags. Risks/study: `O_NONBLOCK` bit assignment forces separate socket `SOCK_NONBLOCK`, and `O_SYNC` is deliberately defined in terms of `__O_SYNC|O_DSYNC`.

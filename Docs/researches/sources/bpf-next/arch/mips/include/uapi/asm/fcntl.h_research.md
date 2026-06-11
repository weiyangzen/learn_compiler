# Research: sources/bpf-next/arch/mips/include/uapi/asm/fcntl.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/fcntl.h`
- MIPS UAPI open/fcntl flag and command definitions, including MIPS-specific `O_SYNC` history.
- Important symbols: file flags (`O_APPEND`, `O_DSYNC`, `__O_SYNC`, `O_SYNC`, `O_DIRECT`), lock commands, 64-bit lock variants on 32-bit, and ABI-specific flock padding macros.
- Study note: the `O_SYNC` compatibility comment is important for historical userspace behavior.

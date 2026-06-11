# Research: sources/bpf-next/arch/microblaze/include/asm/uaccess.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/uaccess.h`
Purpose: user-copy/access primitives for MicroBlaze. Important pieces are `__copy_tofrom_user`, `clear_user`, `get_user`/`put_user` inline asm with exception tables, raw copy helpers, and `strncpy_from_user`/`strnlen_user` declarations. Risks are the hand-written fault-fixup asm and 8-byte special cases; this is a key ABI/security study area.

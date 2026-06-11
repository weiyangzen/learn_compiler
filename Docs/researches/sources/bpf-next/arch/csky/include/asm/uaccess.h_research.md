# Research: sources/bpf-next/arch/csky/include/asm/uaccess.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/uaccess.h`
Implements low-level `__get_user`/`__put_user` helpers and exports raw copy/clear-user entrypoints. The key pieces are exception-table wrapped load/store asm macros for 1/2/4/8-byte access, plus `raw_copy_from_user`, `raw_copy_to_user`, and `__clear_user` hooks. It integrates with generic `asm-generic/uaccess.h`; risk is subtle fault-recovery correctness and 64-bit transfer behavior on a 32-bit core.

# Research: sources/bpf-next/arch/nios2/include/asm/uaccess.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/uaccess.h`
Purpose: Nios II user-memory access primitives and inline asm fast paths. Important pieces are `__clear_user/clear_user`, `raw_copy_{from,to}_user` declarations, `__get_user`/`get_user`, `__put_user`/`put_user`, exception-table snippets, and support for 8-byte values via copying; it depends on `access_ok`, `extable`, and page definitions. Integration role: foundational userspace access layer for syscalls, signals, and misalignment fixups; risks: default-size fallback in `__put_user_common` is marked suspicious in-source and merits review.

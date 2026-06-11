# Research: sources/bpf-next/arch/arc/include/asm/uaccess.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/uaccess.h`
Large ARC user-access implementation. It provides single-value `__get_user`/`__put_user` helpers with exception-table fixups, optimized `raw_copy_from_user`/`raw_copy_to_user` fast paths with constant-size laddering and aligned/unaligned fallbacks, and `__clear_user`. Dependencies include `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS`, exception tables, and generic uaccess wrappers. Risks are high: inline asm is complex, unaligned behavior is config-dependent, and any bug is security-critical.

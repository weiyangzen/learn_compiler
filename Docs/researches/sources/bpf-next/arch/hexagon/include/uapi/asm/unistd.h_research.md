# Research: sources/bpf-next/arch/hexagon/include/uapi/asm/unistd.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/uapi/asm/unistd.h`
Purpose: syscall number exposure for userspace and kernel table generation. Key items: includes `asm/unistd_32.h`, renames `sync_file_range2` to syscall number 84, and undefines plain `__NR_sync_file_range`. Integration: used in three modes per comment: define numbers, declare prototypes, build syscall table. Risks/study: the override means Hexagon’s ABI differs from generic expectations for that syscall name.

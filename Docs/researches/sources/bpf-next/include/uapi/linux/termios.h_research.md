# Research: sources/bpf-next/include/uapi/linux/termios.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/termios.h`
Purpose: thin UAPI forwarding header for terminal I/O types/config. It only includes `<linux/types.h>` and `<asm/termios.h>`, so its integration role is to expose arch-specific termios layout through a stable include path. Risks/study: real ABI content is architecture-defined in the asm header.

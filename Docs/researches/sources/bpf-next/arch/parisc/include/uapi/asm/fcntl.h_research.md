# Research: sources/bpf-next/arch/parisc/include/uapi/asm/fcntl.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/fcntl.h`
Purpose: PA-RISC open/fcntl constants.

Important symbols/configuration:
- Defines arch-specific `O_*` bit values and `F_*64`, socket-owner signal ops, lock types.
- Includes generic fcntl header afterward.

Dependencies/integration:
- User ABI for file opening and fcntl behavior.

Risks/study notes:
- Bit allocations must align with kernel syscall handling and libc expectations.

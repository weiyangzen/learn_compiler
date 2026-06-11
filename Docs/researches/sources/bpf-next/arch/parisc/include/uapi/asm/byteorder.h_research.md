# Research: sources/bpf-next/arch/parisc/include/uapi/asm/byteorder.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/byteorder.h`
Purpose: declares PA-RISC endianness.

Important symbols/configuration:
- Includes `linux/byteorder/big_endian.h`.

Dependencies/integration:
- User/kernel shared endianness contract.

Risks/study notes:
- PA-RISC is exposed here as big-endian.

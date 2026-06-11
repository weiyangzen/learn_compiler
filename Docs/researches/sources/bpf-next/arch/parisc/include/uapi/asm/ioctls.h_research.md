# Research: sources/bpf-next/arch/parisc/include/uapi/asm/ioctls.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/ioctls.h`
Purpose: PA-RISC terminal/socket/ioctl number assignments.

Important symbols/configuration:
- Defines many `TC*`, `TIOC*`, `FIO*` values.
- Mixes `_IOR/_IOW/_IOWR`-constructed values with fixed legacy numbers.
- Includes packet-mode and serial constants.

Dependencies/integration:
- Depends on `asm/ioctl.h` encoding.

Risks/study notes:
- Large user ABI surface; values must remain stable.
- Some comments indicate historical/manual numbering quirks.

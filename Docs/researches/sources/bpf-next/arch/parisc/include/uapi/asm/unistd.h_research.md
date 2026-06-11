# Research: sources/bpf-next/arch/parisc/include/uapi/asm/unistd.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/unistd.h`
Purpose: UAPI syscall-number include switch.

Important symbols/configuration:
- Includes `asm/unistd_64.h` or `asm/unistd_32.h` based on `__LP64__`.
- Defines `LINUX_GATEWAY_ADDR` as `0x100`.

Dependencies/integration:
- User ABI syscall number source.
- `LINUX_GATEWAY_ADDR` ties into syscall gateway/entry conventions.

Risks/study notes:
- Gateway address is architecture ABI and referenced in low-level syscall/return logic.

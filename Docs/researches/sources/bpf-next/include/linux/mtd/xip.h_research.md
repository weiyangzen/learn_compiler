# Research: sources/bpf-next/include/linux/mtd/xip.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mtd/xip.h`
- Purpose: XIP-support glue for MTD, especially for code that must operate while flash is not in array mode.
- Important symbols: `__xipram`, required arch hooks from `asm/mtd-xip.h` (`xip_irqpending`, `xip_currtime`, `xip_elapsed_since`, `xip_iprefetch`, `xip_cpu_idle`).
- Dependencies/integration: enabled only under `CONFIG_MTD_XIP`; `CONFIG_XIP_KERNEL` relocates marked functions into `.xiptext`.
- Risks/study notes: fallback definitions keep code buildable but degrade runtime behavior; the warnings explicitly note that missing arch primitives can make the system unresponsive during erase/write operations.

# Research: sources/bpf-next/arch/arm/mach-lpc32xx/common.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-lpc32xx/common.c`
- Shared LPC32xx helpers. It exposes the 128-bit chip UID, detects IRAM size by probing aliasing behavior, configures MAC PHY pin mode, installs static I/O mappings, and publishes the UID into `system_serial_*` during `arch_initcall`.
- Dependencies: `lpc32xx.h` register macros, raw MMIO access, and ARM map APIs. Risks/study notes: IRAM sizing temporarily writes to memory to detect bank count; `lpc32xx_return_iram()` is exported and also returns DMA and virtual bases for low-level users.

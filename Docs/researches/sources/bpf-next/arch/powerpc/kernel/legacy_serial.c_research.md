# Research: sources/bpf-next/arch/powerpc/kernel/legacy_serial.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/legacy_serial.c`
Purpose: early discovery and registration of legacy 8250-compatible serial ports from device tree across SoC, ISA/LPC, and PCI paths, including boot-console setup.

Important symbols/configuration: `find_legacy_serial_ports()` builds `legacy_serial_ports[]` / `legacy_serial_infos[]` and tracks `legacy_serial_console`; `add_legacy_*_port()` variants parse OF properties like `clock-frequency`, `current-speed`, `reg-shift`, translated addresses, and IRQ parent quirks; `setup_legacy_serial_console()` initializes `udbg` via early ioremap or PIO; `serial_dev_init()` later fixes IRQs/PIO/MMIO mappings and registers a `serial8250` platform device. `CONFIG_PCI` and `CONFIG_SERIAL_8250_CONSOLE` materially expand behavior.

Dependencies/integration: depends on OF traversal/translation, PCI hose helpers, early/normal ioremap, `udbg_uart_*`, `serial8250` platform data, and OF-chosen stdout properties.

Risks: this file mixes very early boot assumptions with later device registration; untranslated PIO and TSI-specific accessors are platform quirks; index assignment/replacement logic can reshuffle earlier entries when location hints collide.

Study notes: separate early-console support from later serial8250 platform registration; the various `add_legacy_*` paths encode board-discovery policy more than UART logic.

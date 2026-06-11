# Research: sources/bpf-next/drivers/mfd/tqmx86.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/tqmx86.c`
- Purpose: platform MFD core for TQ-Systems TQMx86 PLD, discovered via DMI and exposing watchdog, GPIO, and optionally a soft OpenCores I2C controller.
- Important symbols/config: fixed IO port ranges, board-ID to name/clock-rate helpers, module params `gpio_irq` and `i2c1_irq`, mutable resource arrays for optional IRQs, and `ocores_i2c_platform_data` pre-populated with a 24c32 EEPROM at `0x50`.
- Dependencies: DMI for discovery, IO port mapping and direct inb/ioread/iowrite access, MFD core, platform devices, `ocores-i2c` platform data ABI.
- Integration role: DMI callback creates a `"tqmx86"` platform device; probe reads PLD identity, configures shared IRQ routing registers if requested, conditionally registers the soft I2C child, then always registers watchdog and GPIO children.
- Risks: hardware configuration is partly controlled by module parameters rather than firmware description; shared mutable resource structs are patched at runtime; IRQ setup verifies support only by register readback, not by end-to-end interrupt testing.
- Study notes: this is not regmap/I2C-based at all; it is a board PLD MFD implemented through legacy x86 IO space and DMI-driven instantiation.

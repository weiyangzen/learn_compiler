# Research: sources/bpf-next/include/linux/mfd/kempld.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/kempld.h`
Purpose: core definitions for Kontron PLD devices, including register map, feature/version parsing, parent/device/platform structures, and raw accessor prototypes. Important symbols: IO index/data ports, mutex key, version/build/feature/spec registers and extraction macros, feature bits (I2C/watchdog/GPIO/UART/NMI/SMI/SCI), `struct kempld_info`, `struct kempld_device_data`, `struct kempld_platform_data`, and `kempld_read*/write*()` plus mutex helpers. Dependencies/integration: MFD parent code uses this to probe PLD capabilities and register child cells through platform callbacks. Risks/study notes: the hardware uses index/data IO indirection, so concurrent access must respect the mutex contract. Feature detection is mask-based and board/platform callbacks can override mutex/info/cell-registration behavior, so platform integration drives much of the final behavior.

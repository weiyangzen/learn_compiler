# Research: sources/bpf-next/drivers/platform/x86/x86-android-tablets/x86-android-tablets.h

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/x86-android-tablets.h`
Purpose: public interface for the x86 Android tablet quirk framework. Important symbols: `enum x86_acpi_irq_type`, `enum x86_gpiochip_type`, descriptor structs (`x86_acpi_irq_data`, `x86_i2c_client_info`, `x86_spi_dev_info`, `x86_serdev_info`, `x86_dev_info`), helper prototypes `x86_android_tablet_get_gpiod()` and `x86_acpi_irq_helper_get()`, and extern declarations for GPIO software-node arrays plus all per-board `x86_dev_info` objects. Dependencies: GPIO, I2C, SPI, irqdomain bus tokens, platform-device and software-node concepts. Integration role: this header defines the data model used by all board files: device instantiation manifests, optional init/exit callbacks, module preload lists, and GPIO button node groups. Risks: many string fields are mutable `char *` rather than `const char *`, mirroring kernel APIs but allowing accidental modification. Study notes: understanding `x86_dev_info` is key to reading the board files; everything else hangs off this structure.

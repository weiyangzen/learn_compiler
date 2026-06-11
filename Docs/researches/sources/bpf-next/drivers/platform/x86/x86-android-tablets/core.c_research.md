# Research: sources/bpf-next/drivers/platform/x86/x86-android-tablets/core.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/core.c`
- Purpose/integration: orchestration layer for the Android-tablet fixup subsystem. It DMI-matches a board entry, registers software-node groups, instantiates synthetic I2C/SPI/platform/serdev devices, and tears everything down in reverse order on remove.
- Key symbols/deps: `x86_android_tablet_get_gpiod()` is the special early-GPIO helper that fabricates a temporary lookup table against the synthetic platform device; `x86_acpi_irq_helper_get()` translates APIC/GPIOINT/PMIC IRQ descriptions into Linux IRQs; `x86_instantiate_*()` helpers create individual device types from `struct x86_dev_info`; `baytrail_gpiochip_nodes[]` and `cherryview_gpiochip_nodes[]` provide reusable software-node names; `x86_android_tablet_probe()` is the central state machine.
- Risks/study notes: this file relies on substantial global state (`*_count`, arrays, node groups, exit handler), manual unwind, and module-init-time behavior where `-EPROBE_DEFER` is not available, so it preloads modules with `request_module()`. Study the lifetime rules around GPIO lookup tables and remove ordering before changing instantiation logic.

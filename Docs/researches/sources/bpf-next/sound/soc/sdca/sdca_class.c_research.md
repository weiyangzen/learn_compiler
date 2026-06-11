# Research: sources/bpf-next/sound/soc/sdca/sdca_class.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_class.c`
- Purpose: Top-level SoundWire SDCA class driver that binds to supported SDW slaves, creates a device regmap, waits for attach, allocates IRQ infrastructure, and registers per-function auxiliary devices.
- Key symbols: `class_sdw_probe()` sets up `struct sdca_class_drv`, cache-only device regmap, runtime PM, and deferred `boot_work`; `class_wait_for_attach()` gates communication on `SDW_SLAVE_ATTACHED`; `class_boot_work()` allocates IRQ handling and calls `sdca_dev_register_functions()`.
- Dependencies/integration: plugs into the SoundWire bus through `sdw_driver`, exposes shared state in `sdca_class_drv`, and uses `sdca_device.c`, `sdca_interrupts.c`, and `sdca_function_device.c`.
- Risks/study notes: initialization is asynchronous via workqueue, so later consumers rely on PM/attach ordering; device regmap marks most registers volatile/precious except interrupt masks, making cache behavior important across suspend/resume.

# Research: sources/bpf-next/include/linux/platform_device.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_device.h`
Purpose: core Linux platform-device/platform-driver API. Key symbols: `struct platform_device`, `platform_device_info`, `struct platform_driver`, many registration/resource/IRQ helpers, convenience macros like `module_platform_driver()`, and PM sleep op wiring. Depends on the generic device model; integration role is the foundational bus abstraction used by nearly every platform-data header above. Risks/study: many helpers deep-copy data/properties, while others require explicit lifetime management; note the strong separation between simple legacy registration and fuller `platform_device_register_full()`.

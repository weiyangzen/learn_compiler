# Research: sources/bpf-next/include/linux/isa.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/isa.h`
Purpose: ISA bus driver API and module-registration helpers. Important symbols: `struct isa_driver`, registration/unregistration APIs gated by `CONFIG_ISA_BUS_API`, helper macros `module_isa_driver*()`, and `max_num_isa_dev()`. Dependencies: generic device model, PM message type, and module init/exit macros. Risks/study notes: when ISA bus API is disabled, registration returns `-ENODEV`, so drivers must rely on build-time availability; the helper macros also encode a specific model where multiple logical ISA instances share one driver object.

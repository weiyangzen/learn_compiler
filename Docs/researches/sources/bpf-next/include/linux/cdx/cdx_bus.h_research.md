# Research: sources/bpf-next/include/linux/cdx/cdx_bus.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/cdx/cdx_bus.h`
Purpose: public CDX bus model for controllers, devices, drivers, bus ops, and MSI/master/reset control. Important symbols are `struct cdx_controller`, `struct cdx_device`, `struct cdx_driver`, config op callbacks, device ID macros, resource access macros, and registration/reset/MSI helpers. Dependencies include the device model, mod_devicetable, MSI/IRQ domains, resources, mutexes, and debugfs types; integration role is the main bus ABI between the core CDX framework and both controller-side and function drivers. Risks/study notes: device configuration is multiplexed through tagged `struct cdx_device_config`, driver matching supports override-only semantics, and MSI APIs disappear behind CONFIG guards.

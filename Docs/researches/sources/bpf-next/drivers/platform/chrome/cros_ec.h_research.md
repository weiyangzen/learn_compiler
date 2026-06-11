# Research: sources/bpf-next/drivers/platform/chrome/cros_ec.h

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec.h`
Public header for the ChromeOS EC core. It declares `cros_ec_device_alloc()`, register/unregister, PM-stage helpers, and the shared IRQ thread entry point used by multiple transports. Integration role: lightweight API surface for transport drivers (`i2c`, `lpc`, `ishtp`) and PM callbacks.

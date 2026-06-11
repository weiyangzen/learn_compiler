# Research: sources/bpf-next/drivers/usb/chipidea/host.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/host.h`
- Purpose: config-gated declarations for ChipIdea host-role support.
- Important symbols: `ci_hdrc_host_init()`, `ci_hdrc_host_destroy()`, `ci_hdrc_host_driver_init()` plus no-op/`-ENXIO` stubs.
- Dependencies/integration: lets `core.c` compile against host helpers regardless of `CONFIG_USB_CHIPIDEA_HOST`.
- Risks/study notes: the split between init/destroy/driver-init mirrors the subsystem structure: EHCI driver overrides are registered at module init, while per-controller role registration is per-device.

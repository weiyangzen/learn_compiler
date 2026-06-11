# Research: sources/bpf-next/drivers/pnp/core.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/core.c`
Purpose: core allocation/registration path for PnP protocols and devices. Important symbols: `pnp_register_protocol()`, `pnp_alloc_dev()`, `__pnp_add_device()`, `pnp_add_device()`, global lists `pnp_protocols`/`pnp_global`, and debug module parameter `pnp_debug`. Dependencies/integration: initializes the `pnp` bus via `subsys_initcall`, sets protocol/device names, and exposes platform-device discovery state through `pnp_platform_devices`. Risks/study notes: protocol number assignment scans existing entries in a slightly nonobvious way; resource/options/id teardown is centralized in the device release callback, so ownership bugs show up late.

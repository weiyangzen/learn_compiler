# Research: sources/bpf-next/include/linux/bus/stm32_firewall_device.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/bus/stm32_firewall_device.h`
Purpose: device-side API for discovering firewall associations from DT and requesting/releasing access. Important symbols are `STM32_FIREWALL_MAX_EXTRA_ARGS`, `struct stm32_firewall`, runtime helpers like `stm32_firewall_get_firewall()`, `*_grant_access*()`, and the all-in-one allocator/grant helper. Dependencies are DT/platform/device types and the opaque controller type; integration role is the consumer side of the STM32 firewall framework. Risk/study note: comments warn that `*_by_id()` calls are unsafe unless IDs came from parsed DT metadata, and CONFIG stubs uniformly degrade to `-ENODEV`.

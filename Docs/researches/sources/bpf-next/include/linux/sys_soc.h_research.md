# Research: sources/bpf-next/include/linux/sys_soc.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/sys_soc.h`
- Purpose: SoC bus registration/matching API for exposing SoC identity as a device and matching platform quirks against that identity.
- Important symbols/config: `soc_device_attribute`, `soc_device_register/unregister()`, `soc_device_to_device()`, `soc_attr_read_machine()`, and `soc_device_match()` gated by `CONFIG_SOC_BUS`.
- Dependencies/integration: depends on device core; platform code registers SoC descriptors and other code can match against attribute tables.
- Risks/study notes: `soc_device_match()` compiles to `NULL` when the bus is disabled, so callers need fallback paths. Attribute pointers are externally owned inputs; lifetime rules are not documented here.

# Research: sources/bpf-next/drivers/macintosh/windfarm_smu_controls.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_smu_controls.c`
- Purpose: discovers SMU-managed fans from OF and exposes them as Windfarm controls.
- Key symbols: `struct smu_fan_control`, `smu_set_fan()`, `smu_fan_create()`, and the global `smu_supports_new_fans_ops` fallback from “new” to “old” SMU fan command format.
- Dependencies/integration: depends on SMU command queueing, OF `rpm-fans`/`pwm-fans` nodes, and Windfarm control registration. Name normalization is entirely based on `location` strings.
- Risks: `get_value` returns cached last-written state rather than hardware state. Location-string handling is hand-maintained and case-sensitive in many branches. The command buffers write `u16` values via casts, so endianness/alignment assumptions are baked in.

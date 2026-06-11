# Research: sources/bpf-next/drivers/hwtracing/stm/dummy_stm.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/dummy_stm.c`
- Test/dummy STM device module that discards packets and optionally fails link requests based on channel bitmask.
- Important symbols/config: module params `nr_dummies`, `fail_mode`, `master_min`, `master_max`, `nr_channels`; `dummy_stm_packet()` and `dummy_stm_link()`.
- Integration role: exercises STM class behavior without real hardware.
- Risks/study notes: useful for policy/link testing; DEBUG path can trace emitted packets but is compiled out here.

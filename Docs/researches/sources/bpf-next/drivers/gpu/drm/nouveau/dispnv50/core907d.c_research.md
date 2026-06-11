# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core907d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core907d.c`
- Purpose: `907d` specialization, mainly for caps notifier layout and newer head/output/CRC ops.
- Important symbols: `core907d_caps_init()` polls `NV907D_CORE_NOTIFIER_3.CAPABILITIES_4.DONE` instead of the older notifier field; function table selects `head907d`, `dac907d`, `sor907d`, and `crc907d` under `CONFIG_DEBUG_FS`. Risk/study note: capability read path still reuses `core507d_read_caps()`, so only the completion format differs here.

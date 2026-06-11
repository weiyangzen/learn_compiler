# Research: sources/bpf-next/drivers/firmware/meson/meson_sm.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/meson/meson_sm.c`
Purpose: Amlogic secure monitor client exposing generic SMC calls plus buffered read/write helpers and a sysfs serial attribute. Important symbols are `struct meson_sm_chip`, the `gxbb_chip` command table, `meson_sm_call()`, `meson_sm_call_read()`, `meson_sm_call_write()`, `meson_sm_get()`, and probe-time shared-memory mapping. Dependencies: ARM SMCCC, DT match data, `ioremap_cache()`, and exported firmware API header `<linux/firmware/meson/meson_sm.h>`. Integration role: low-level secure monitor transport for other Meson subsystems and device-tree children. Risks/study notes: command availability is table-driven per chip; shared memory bases come from secure monitor calls and are blindly cache-mapped if nonzero.

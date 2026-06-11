# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-msglog.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-msglog.c`
- Purpose: exposes the OPAL in-memory console buffer as a readable sysfs binary attribute.
- Important symbols/config: `struct memcons`, `MEMCONS_MAGIC`, `memcons_copy()`, `memcons_init()`, `opal_msglog_attr`, `opal_msglog_init()/sysfs_init()`.
- Dependencies: DT property `"ibm,opal-memcons"`, `phys_to_virt()`, sysfs bin attributes, memory barriers, `memory_read_from_buffer()`.
- Integration role: caches the firmware memcons pointer during OPAL init and later publishes `/sys/firmware/opal/msglog`.
- Risks: relies on firmware-provided physical addresses and magic; wrap handling and position math are subtle; corruption is only partially detected (`out_pos > obuf_size`).
- Study notes: `memcons_get_size()` returns input plus output buffer sizes, but reads only the output side via `out_pos`.

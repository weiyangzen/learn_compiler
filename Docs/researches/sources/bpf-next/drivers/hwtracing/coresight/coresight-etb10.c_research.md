# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etb10.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etb10.c`
- Purpose: Driver for the legacy ETB10 on-chip trace buffer, supporting both sysfs-controlled capture and perf AUX-buffer streaming.
- Important symbols: `struct etb_drvdata` tracks mapped buffer, trigger count, reader exclusivity, and current perf session PID; `__etb_enable_hw()` resets RAM and starts capture; `__etb_disable_hw()` flushes and stops formatting; `etb_dump_hw()` reads ETB RAM into software memory; `etb_update_buffer()` copies captured trace into perf pages.
- Integration role: registered as a CoreSight sink buffer device with sink ops for enable/disable and perf buffer lifecycle; also exposes a misc device for raw sysfs-style reads of buffered data.
- Dependencies: CoreSight claim/disclaim and barrier packet helpers, ETM perf glue, miscdevice, runtime PM, optional `atclk`, and AMBA probing.
- Risks/study notes: sysfs and perf modes are explicitly mutually exclusive; perf mode is also PID-scoped. Buffer read/write pointers are frame-aligned assumptions, and misalignment forces truncation/barrier insertion to help decoders recover.

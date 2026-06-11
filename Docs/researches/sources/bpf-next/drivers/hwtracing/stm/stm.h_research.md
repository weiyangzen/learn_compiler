# Research: sources/bpf-next/drivers/hwtracing/stm/stm.h

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/stm.h`
- Internal STM subsystem header defining runtime objects and private APIs shared by `core.c`, `policy.c`, and protocol drivers.
- Important symbols: `struct stm_device`, `struct stm_source_device`, `struct stm_output`, `struct stm_protocol_driver`, `struct stp_master`, plus internal helpers for policy lookup and protocol registration.
- Integration role: establishes locking domains and object relationships used across the STM subsystem.
- Study note: `stm_output.pdrv_private` is the extension hook protocol drivers use for per-link state such as SyS-T metadata.

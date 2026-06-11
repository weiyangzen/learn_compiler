# Research: sources/bpf-next/drivers/hwtracing/stm/core.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/core.c`
- Core STM class implementation. Provides STM device/source classes, character device I/O, source-to-device linking, master/channel allocation, protocol registration, mmap/write/ioctl paths, runtime PM handling, and exported APIs.
- Important symbols: classes `stm_class` and `stm_source_class`; lookup/ref helpers `stm_find_device()/stm_put_device()`; allocation flow `stm_output_assign()`; exported `stm_register_device()`, `stm_source_register_device()`, `stm_source_write()`, `stm_register_protocol()`, `stm_data_write()`.
- Dependencies/integration: depends on `stm.h`, configfs policy helpers in `policy.c`, and protocol drivers implementing `struct stm_protocol_driver`; Intel STH registers as an STM device, while console/ftrace/heartbeat register as STM sources.
- Risks/study notes: synchronization is layered (`SRCU` for source->stm dereference, mutex/spinlock for link lists, policy mutex for protocol/policy binding); user-facing character device IOCTL/mmap semantics depend on a prior policy assignment and optional device MMIO exposure.

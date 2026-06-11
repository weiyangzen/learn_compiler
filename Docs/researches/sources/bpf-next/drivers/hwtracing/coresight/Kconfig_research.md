# Research: sources/bpf-next/drivers/hwtracing/coresight/Kconfig

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/Kconfig`
Large feature matrix for the CoreSight tracing subsystem on ARM/ARM64 with OF/ACPI. `CORESIGHT` enables the framework and selects major dependencies (`ARM_AMBA`, `PERF_EVENTS`, `CONFIGFS_FS`); subsequent symbols gate sinks/links (`TMC`, `TPIU`, `ETB`, `CATU`, `CTCU`, `CTI`, `TRBE`, `TPDM/TPDA`, etc.), sources (`ETM3X`, `ETM4X`, `STM`), helpers, dummy drivers, and KUnit tests. Integration role is to define the trace-component build graph and feature coupling. Study notes: several options are layered with precise dependency chains, and some expose policy toggles (`ETM4X_IMPDEF_FEATURE`, CPU-debug default-on) that affect runtime behavior without adding new source files.

# Research: sources/bpf-next/drivers/powercap/Makefile

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/powercap/Makefile`
- Purpose/integration: object selection for the powercap subsystem, keyed directly off the Kconfig symbols in this directory.
- Key points/risks: `powercap_sys.o` is built with `CONFIG_POWERCAP`; DTPM core/backends, Intel RAPL variants, idle injection, and ARM SCMI powercap are compiled independently. Study note: `INTEL_RAPL_CORE` produces `intel_rapl_common.o`, so frontend drivers share common code rather than building it twice.

# Research: sources/bpf-next/include/linux/vmcore_info.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vmcore_info.h`
Declares the crashdump/vmcore metadata interface used to publish build- and layout-sensitive facts to kdump consumers. Core symbols are the note sizing macros, `crash_notes`, `vmcoreinfo_append_str()`, and the `VMCOREINFO_*` formatting macros for symbols, sizes, offsets, config bits, and build ID. Integration is with ELF note generation and crash paths; the ABI sensitivity is high because offsets/sizes emitted here must match the running kernel image exactly.

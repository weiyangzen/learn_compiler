# Research: sources/bpf-next/arch/x86/events/intel/pt.h

Source group: `group-000910-78a280bc8ebc`
Grouped report: `Docs/researches/groups/group-000910-78a280bc8ebc_research.md`

## `sources/bpf-next/arch/x86/events/intel/pt.h`
- Purpose: shared Intel PT data structures, buffer metadata, and small helpers/macros for the PT driver.
- Important symbols/config: `TOPA_PMI_MARGIN`, `TOPA_SHIFT`, `sizes()`, `struct topa_entry`, `struct pt_pmu`, `struct pt_buffer`, `struct pt_filter`/`pt_filters`, and per-CPU `struct pt`.
- Dependencies: Linux perf core types, list/local counter types, and PT CPUID sizing constants from included arch headers.
- Integration role: defines the ABI between PT control code and buffer/filter management in `pt.c`; `struct topa_entry` layout must match hardware bitfields exactly.
- Risks: bitfield layout in `struct topa_entry` is hardware-facing and sensitive to compiler/layout assumptions; `struct pt_buffer` state is shared across interrupt and normal paths, so field semantics matter for correctness.
- Study notes: understand `struct pt_buffer` first; most of `pt.c` manipulates its `cur/cur_idx/output_off/head/data_size` fields. `sizes(tsz)` is the decode for ToPA entry size encoding.

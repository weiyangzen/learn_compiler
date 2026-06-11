# Research: sources/binutils-gdb/gprofng/src/hwc_arm64_amcc.h

Source group: `group-000475-77a9df8f4d1b`
Grouped report: `Docs/researches/groups/group-000475-77a9df8f4d1b_research.md`

## `sources/binutils-gdb/gprofng/src/hwc_arm64_amcc.h`

Purpose: provides `arm64_amcc_list[]`, a raw PMU event catalog for an ARM64 AMCC target. It maps symbolic names to raw event numbers and short descriptions.

Important symbols/configuration:
- `I(nm, event, mtr)` uses `INIT_HWC(..., event, PERF_TYPE_RAW)`; no umask packing here.
- Groups are branch, bus, cache, clock, core imp def, exception, instruction, intrinsic, memory, pipeline.
- Contains both architected-style events (`cpu_cycles`, `inst_retired`) and implementation-defined events (`btb_mis_pred`, stall reasons, page-walk hits).

Dependencies/integration:
- Depends on `Hwcentry`, `INIT_HWC`, `PERF_TYPE_RAW`, and `STXT`.
- Data integrates into the same gprofng event-selection path as x86/AMD tables, but ARM encodings are single raw event numbers.

Risks:
- Raw event IDs above standard ARM architectural ranges are implementation-defined; portability across AMCC-derived cores is likely limited.
- Descriptions are concise and sometimes ambiguous about attribution or privilege filtering.
- No alias/recommended layer is present, so user-facing stability depends directly on this raw table.

Study notes:
- The table mixes architectural PMU names with vendor-specific pipeline stall signals, which is useful for both generic profiling and microarchitectural diagnosis.
- Presence of page-walk stage hit events suggests deeper MMU/TLB analysis support than the more minimal ARM tables.

# Research: sources/binutils-gdb/gprofng/src/hwc_arm_ampere_1.h

Source group: `group-000475-77a9df8f4d1b`
Grouped report: `Docs/researches/groups/group-000475-77a9df8f4d1b_research.md`

## `sources/binutils-gdb/gprofng/src/hwc_arm_ampere_1.h`

Purpose: declares `arm_ampere_1_list[]`, an event registry for Ampere ARM cores, combining ARMv8 PMUv3 architected events with a large set of Ampere implementation-defined counters.

Important symbols/configuration:
- Same ARM-style `I(nm, event, mtr)` macro with `PERF_TYPE_RAW`.
- Adds many descriptions that explicitly mention `Unit: armv8_pmuv3_0`, preserving perf PMU provenance in help text.
- Sections include branch, bus, cache, core imp def, exception, instruction, intrinsic, memory, pipeline, spe.
- Contains high-value implementation-defined groups: BPU, FSU, IXU, L1/L2 prefetch, MMU walk faults, watchpoint/breakpoint matches.

Dependencies/integration:
- Depends on common counter-registration machinery plus string macros.
- Integration role is broader than a plain event map: it encodes both generic ARM PMU events and Ampere-specific observability features exposed through raw IDs.

Risks:
- Mixed architectural and implementation-defined namespaces may confuse consumers expecting standard ARM semantics.
- Some descriptions expose errata warnings directly (`stall`, `stall_frontend`, `stall_slot_frontend`), so higher-level tooling should avoid blindly recommending those events.
- A few strings appear truncated or terse (`l2c_snoop` -> “Bus request sn”), indicating documentation quality issues.

Study notes:
- This is the richest ARM table in the prompt and likely intended for serious core-performance analysis, not just portability.
- SPE-related counters (`sample_*`) are included directly, unlike some simpler tables.
- The event space uses both small architectural codes and large implementation-defined values like `0xdxxx` and `0x40xx`.

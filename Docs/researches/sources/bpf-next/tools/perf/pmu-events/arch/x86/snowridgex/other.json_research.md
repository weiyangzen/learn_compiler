# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/other.json

Source group: `group-004530-27de44c772ca`
Grouped report: `Docs/researches/groups/group-004530-27de44c772ca_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/other.json`
Purpose: miscellaneous Snow Ridge X PMU definitions that do not fit pure memory or pipeline buckets, including bus-lock accounting, interrupt visibility, deprecated stall aliases, and additional offcore-response “any response” / “outstanding” events.

Important symbols/configuration:
- `BUS_LOCK.*` all use `EventCode: 0x63`; `BUS_LOCK.SELF_LOCKS` is edge-detected and replaces deprecated `BUS_LOCK.ALL`.
- `BUS_LOCK.BLOCK_CYCLES` and `BUS_LOCK.LOCK_CYCLES` count blocked cycles with `UMask: 0x2` and `0x1` respectively; deprecated `CYCLES_*` names mirror them.
- `HW_INTERRUPTS.*` uses `EventCode: 0xcb` with separate modes for received interrupts, masked cycles, and pending-while-masked cycles.
- `C0_STALLS.LOAD_*` entries are explicitly deprecated and point at `MEM_BOUND_STALLS.*` events not shown in this subset.
- `OCR.*` entries again use `EventCode: 0xB7`, `UMask: 0x1`, and `MSRIndex`/`MSRValue`; `OUTSTANDING` variants use only `MSRIndex: 0x1a6` and encode latency-style counting in the high bit of `MSRValue`.

Dependencies:
- Depends on the same perf JSON event loader and on support for offcore MSR programming.
- Cross-file dependency is visible in the deprecation messages: this file assumes consumers can map users from old names to replacement names defined elsewhere.

Integration role:
- Extends the Snow Ridge X event namespace with lock/interruption observability and generic offcore-response views that complement the more specialized selectors in `memory.json`.

Risks:
- Deprecated aliases reference replacement events that are not present in this file, so partial ingestion without the full Snow Ridge X directory would leave dangling guidance.
- `OUTSTANDING` events appear to change interpretation from “count transactions” to “accumulate cycles until response”; consumers must not treat them like plain event counters.
- Bus-lock events distinguish self-issued locks from cycles blocked by others; misreading the naming can invert ownership attribution.

Study notes:
- This file is the clearest place to see two OCR modes: “`ANY_RESPONSE`” for broad transaction counting and “`OUTSTANDING`” for latency exposure.
- The `HW_INTERRUPTS.PENDING_AND_MASKED` description is unusually detailed and documents exact architectural gating conditions; it is more behaviorally constrained than the shorter descriptions around it.

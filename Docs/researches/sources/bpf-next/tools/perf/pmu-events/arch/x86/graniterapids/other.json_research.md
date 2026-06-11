# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/other.json

Source group: `group-004487-a2c77989399a`
Grouped report: `Docs/researches/groups/group-004487-a2c77989399a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/other.json`

Purpose: small Granite Rapids core-PMU event table for assorted assists, interrupt delivery, offcore streaming-write responses, and queue-full backpressure. It is declarative data, not executable logic.

Important symbols/configuration:
- Common schema fields: `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, optional `CounterMask`, `MSRIndex`, `MSRValue`, `PublicDescription`.
- `ASSISTS.*` uses `EventCode 0xc1` with different `UMask` values to separate broad hardware assists from page faults.
- `HW_INTERRUPTS.*` uses `EventCode 0xcb` for received, masked, and pending+masked interrupt counts.
- `OCR.STREAMING_WR.ANY_RESPONSE` is notable because it spans `EventCode: "0x2A,0x2B"` and requires MSR programming (`0x1a6,0x1a7` with `0x10800`), so the JSON encodes extra offcore-response filter state.
- `XQ.FULL_CYCLES` adds `CounterMask: "1"` to count active cycles where uncore request queues cannot accept more work.

Dependencies:
- Depends on perf’s PMU-events JSON loader understanding Intel-specific fields like multi-event `EventCode`, offcore response MSR filters, and `CounterMask`.
- Event semantics depend on Granite Rapids core PMU encodings and available counters (`0-7`, or narrower for OCR/XQ).

Integration role:
- Supplies a narrow “miscellaneous” event group that complements larger pipeline/cache tables.
- The OCR and XQ entries are especially relevant for diagnosing memory-system response behavior and uncore admission pressure from core-side measurements.

Risks:
- `ASSISTS.HARDWARE` is intentionally broad and overlaps many mechanisms; it is easy to over-interpret without pairing it with narrower assist events.
- OCR encoding is fragile: wrong MSR programming would silently change meaning.
- Mixed counter availability (`0-3` vs `0-7`) means generic tooling must honor per-event counter constraints.

Study notes:
- Treat this file as a set of special-case observability hooks rather than a comprehensive domain.
- The extra MSR fields are the main pattern to remember; they distinguish filter-driven events from simple `EventCode`/`UMask` events.

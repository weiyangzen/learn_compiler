# Research: sources/bpf-next/drivers/macintosh/via-pmu-event.h

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/via-pmu-event.h`
Purpose: shared PMU event identifiers and function declaration.

Important symbols/configuration: `PMU_EVT_POWER`, `PMU_EVT_LID`, `via_pmu_event()` prototype.

Dependencies: none beyond consumers.

Integration role: links `via-pmu.c` event decoding to `via-pmu-event.c`.

Risks: only two event types are defined; extension would require coordinated producer/consumer updates.

Study notes: SPDX-marked GPL-2.0 header, unlike some neighboring legacy files.

# Research: sources/bpf-next/drivers/macintosh/via-pmu-event.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/via-pmu-event.c`
Purpose: exposes PMU-originated power and lid events as a Linux input device.

Important symbols/configuration: late init only on `PMU_KEYLARGO_BASED`; event sink `via_pmu_event(int key, int down)`; advertised capabilities `KEY_POWER` and `SW_LID`.

Dependencies: input subsystem, PMU model query, event IDs from `via-pmu-event.h`.

Integration role: helper for `via-pmu.c` environment interrupt handling, turning PMU event bits into standard input events.

Risks: no teardown path; silently ignores events if initialization never ran.

Study notes: this file contains only the input-device side; actual PMU event decoding happens in `via-pmu.c`.

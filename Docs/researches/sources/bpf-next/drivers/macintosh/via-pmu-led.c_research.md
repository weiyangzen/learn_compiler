# Research: sources/bpf-next/drivers/macintosh/via-pmu-led.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/via-pmu-led.c`
Purpose: LED class interface for a PMU-controlled front LED.

Important symbols/configuration: async request state `pmu_blink_req`, `requested_change`; completion callback `pmu_req_done()`; LED classdev `pmu_led` named `"pmu-led::front"`.

Dependencies: PMU request API, LED subsystem, OF root model matching.

Integration role: on specific KeyLargo-based PowerBook/iBook/PowerMac models, registers a LED class device and translates brightness on/off into PMU command `0xee,4,0,<state>`.

Risks: only remembers the latest pending change; no unregister path; depends on global `pmu_sys_suspended`; supports only `LED_OFF`/`LED_FULL`.

Study notes: the callback reissues a request if a newer state arrived while the prior PMU request was in flight, effectively coalescing updates.

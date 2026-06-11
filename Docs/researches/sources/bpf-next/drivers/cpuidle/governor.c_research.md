# Research: sources/bpf-next/drivers/cpuidle/governor.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/governor.c`
- Purpose: cpuidle governor registry and governor switching logic.
- Important symbols/config: `param_governor` boot/module parameter storage; `cpuidle_governors` list; `cpuidle_curr_governor` and `cpuidle_prev_governor`; `cpuidle_governor_latency_req()` merges device, CPU resume-latency, and CPU wakeup-latency QoS constraints.
- Dependencies: cpuidle device list/core lock, PM QoS, CPU device lookup.
- Integration role: registering a governor can immediately switch to it based on name match or rating; switching disables devices under the old governor, swaps the governor pointer, reenables devices, then reinstalls the idle handler.
- Risks/study notes: governor switching assumes all device enable/disable hooks are safe under `cpuidle_lock`; latency requirement computation picks the minimum effective QoS ceiling by combining global and per-device constraints.

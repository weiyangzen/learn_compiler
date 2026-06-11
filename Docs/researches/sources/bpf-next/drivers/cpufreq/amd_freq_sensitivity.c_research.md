# Research: sources/bpf-next/drivers/cpufreq/amd_freq_sensitivity.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/amd_freq_sensitivity.c`
Purpose: optional bias helper for the ondemand governor that uses AMD processor feedback MSRs to decide when a workload is not frequency-sensitive and should run at a lower frequency.

- Important symbols: per-CPU `cpu_data` caches previous actual/reference counters and prior chosen frequency; `amd_powersave_bias_target()` is the registered callback; constants define sensitivity scale and default bias.
- Behavior: reads `MSR_AMD64_FREQ_SENSITIVITY_ACTUAL` and `REFERENCE`, computes deltas, derives a sensitivity score, and if the workload appears not CPU-bound, biases the next target toward current/min/lower-table frequency.
- Dependencies: x86 MSR access, CPU feature detection, a PCI presence check for supported AMD/Hygon systems, and the `cpufreq_ondemand` internal registration hooks.
- Integration role: not a standalone cpufreq driver; it augments ondemand via `od_register_powersave_bias_handler()`.
- Risks:
  - The `clamp(sensitivity, 0, POWERSAVE_BIAS_MAX);` call does not store the returned value, so the apparent intent to clamp may be ineffective.
  - Feedback-counter wrap or zero-reference cases force “stay at current frequency”, which is safe but may reduce responsiveness.
- Study notes: this is old-style governor-coupled infrastructure, unlike newer drivers that expose richer perf controls directly.

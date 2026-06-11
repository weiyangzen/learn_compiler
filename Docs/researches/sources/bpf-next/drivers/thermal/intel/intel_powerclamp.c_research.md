# Research: sources/bpf-next/drivers/thermal/intel/intel_powerclamp.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_powerclamp.c`
Implements package-level idle injection as a thermal cooling device, using package C-state residency counters to calibrate and modulate injected idle windows. Important knobs are module params `duration`, `cpumask`, `max_idle`, `window_size`, global `powerclamp_data`, and the idle-inject callbacks; dependencies are x86 MWAIT/MSRs, the idle-inject subsystem, thermal cooling devices, and debugfs, with study focus on runtime calibration heuristics and several parameter/error paths that are subtle because cpumask allocation and clamping state are globally serialized.

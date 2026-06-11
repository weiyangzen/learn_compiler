# Research: sources/bpf-next/sound/soc/intel/avs/dsp.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/dsp.c`
Purpose: mid-level DSP resource management for core power/reset/stall, module instance lifetime, and pipeline creation/deletion. Important symbols are the core state functions, reference-counted `avs_dsp_get_core()` / `avs_dsp_put_core()`, and module/pipeline helpers that combine local IDA allocation with IPC. Dependencies include platform DSP ops, module metadata tables, D0ix control helpers, and IPC instance/pipeline commands. Integration role: this is the stateful orchestrator above raw IPC and below topology/path logic. Risks/study notes: non-main cores are reference-counted in software and tied to D0ix disable depth, so leaks in module lifetime directly affect power state; main core is treated specially throughout.

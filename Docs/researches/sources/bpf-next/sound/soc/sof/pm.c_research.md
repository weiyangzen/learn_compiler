# Research: sources/bpf-next/sound/soc/sof/pm.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/pm.c`
- Purpose: generic SOF firmware boot, system/runtime suspend, and resume orchestration.
- Important symbols/configuration: module param `on_demand_boot` can override descriptor policy; `snd_sof_boot_dsp_firmware()` loads firmware, runs it, resumes tracing, restores pipelines, and issues context-restore; `sof_suspend()` chooses target D-state, tears down pipelines, suspends tracing/clients, optionally sends `ctx_save`, and invokes platform suspend; `sof_resume()` powers hardware back up and either boots firmware or leaves it in `PREPARE` for on-demand boot.
- Dependencies/integration: interacts with IPC PM ops, topology ops, platform ops, tracing, client notifications, and stream state helpers from `sof-audio.c`.
- Risks: FW state transitions are subtle across D0 low-power vs D3 paths; suspend behavior differs for S0ix vs S3/S4/S5; errors in pipeline restore or context restore can leave hardware up but firmware partially reconstructed.
- Study notes: this file is the control-plane glue for nearly every suspend/resume corner case in the visible subset.

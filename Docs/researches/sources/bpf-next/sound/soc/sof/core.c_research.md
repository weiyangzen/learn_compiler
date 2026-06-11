# Research: sources/bpf-next/sound/soc/sof/core.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/core.c`
- Purpose: SOF device lifecycle, environment selection, firmware boot state machine, machine-driver binding, and platform/component registration.
- Important symbols: module params for firmware/topology/IPC overrides and debug/timeouts; `sof_set_fw_state()`, `snd_sof_device_probe/remove/shutdown()`, `sof_machine_check()`, `sof_select_ipc_and_paths()`, `sof_probe_continue()`.
- Dependencies: platform ops tables, machine-selection helpers, firmware/profile resolver, IPC/debug/trace subsystems, runtime PM, client registration.
- Integration role: this is the orchestration hub that probes the DSP, selects machine/topology/fw paths, initializes IPC/debug, boots firmware, registers DAI/component + machine drivers, and tears everything down.
- Risks/study notes: probe may run asynchronously if `SND_SOC_SOF_PROBE_WORK_QUEUE` is set; ops can be reinitialized after file-profile resolution changes IPC type; nocodec fallback is controlled by both config and debug flags.

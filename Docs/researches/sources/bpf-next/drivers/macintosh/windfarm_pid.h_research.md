# Research: sources/bpf-next/drivers/macintosh/windfarm_pid.h

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_pid.h`
- Purpose: declares the PID parameter/state structs and history limits used across Windfarm.
- Key symbols: `WF_PID_MAX_HISTORY`, `WF_CPU_PID_MAX_HISTORY`, `struct wf_pid_param`, `struct wf_cpu_pid_param`, and the associated state structs.
- Dependencies/integration: defines the in-memory contract between platform drivers and `windfarm_pid.c`.
- Risks/study notes: the comments note that on-the-fly parameter updates are not supported. The CPU state uses `powers[WF_PID_MAX_HISTORY]` even though a separate `WF_CPU_PID_MAX_HISTORY` macro exists; both are 32 here, so it works but the naming is easy to misread.

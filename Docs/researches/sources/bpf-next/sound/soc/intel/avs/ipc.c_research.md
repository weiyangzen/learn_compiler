# Research: sources/bpf-next/sound/soc/intel/avs/ipc.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/ipc.c`
Purpose: AVS IPC transport, reply/notification processing, D0ix coordination, and DSP recovery scheduling. Important logic includes `avs_dsp_send_msg*()`, the completion-based busy/reply wait flow, notification processing in `avs_dsp_process_notification()`, and `avs_dsp_exception_caught()` / recovery work. Dependencies are platform HIPC register layouts from `avs_spec`, runtime PM, debug/logging helpers, and DSP reboot/stream teardown helpers. Integration role: this is the communication backbone used by essentially every firmware-facing subsystem. Risks/study notes: timeout handling deliberately treats missing replies as fatal and triggers recovery; correctness depends on subtle completion/reinit ordering between IRQ thread and sender-side locks.

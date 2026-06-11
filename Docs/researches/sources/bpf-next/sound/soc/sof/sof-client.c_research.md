# Research: sources/bpf-next/sound/soc/sof/sof-client.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client.c`
- Purpose: core SOF client-device framework built on `auxiliary_device`, plus IPC helpers, client registration, firmware-state notifications, and suspend/resume fanout.
- Important symbols/config: `struct sof_client_dev_entry` owns the embedded `struct sof_client_dev`; `sof_client_dev_register()`/`unregister()` manage auxiliary children; `sof_client_ipc_*()` wrap IPC3 vs IPC4 size conventions; optional debug client registration is compiled behind `CONFIG_SND_SOC_SOF_DEBUG_*`.
- Dependencies/integration/risks: integrates directly with `struct snd_sof_dev`, its client lists, and IPC/event handler lists. Visible risks: register paths use `client_event_handler_mutex` while unregister paths use `ipc_client_mutex`, so event-list locking is inconsistent; `sof_client_ipc_rx_message()` validates IPC3 size with `sizeof(hdr)` where `hdr` is a pointer, which is a suspiciously weak size check.

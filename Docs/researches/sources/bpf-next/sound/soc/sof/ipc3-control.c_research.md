# Research: sources/bpf-next/sound/soc/sof/ipc3-control.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/ipc3-control.c`
- Purpose: IPC3 kcontrol transport, cache refresh, user-kcontrol get/put handlers, DSP-originated control notifications, and per-widget control setup.
- Important symbols: `sof_ipc3_set_get_kcontrol_data()`, `sof_ipc3_refresh_control()`, mixer/switch/enum/bytes get/put functions, `sof_ipc3_bytes_ext_put/get`, `snd_sof_update_control()`, `sof_ipc3_control_update()`, `sof_ipc3_widget_kcontrol_setup()`, `sof_ipc3_set_up_volume_table()`, and exported `tplg_ipc3_control_ops`.
- Dependencies: relies on widget/control lists in `sdev`, IPC `set_get_data` backend, PM runtime state, topology-owned `snd_sof_control` objects, and ALSA control private structs.
- Integration role: this is the IPC3 implementation behind topology control ops; it translates ALSA control actions into SOF component IPCs and keeps host-side caches coherent with DSP state.
- Risks: large control payloads depend on chunking logic in `ipc3.c`. Bytes controls keep rollback copies via `old_ipc_control_data`; that recovery path is important but only for set failures. Notification handling trusts control type/index matching within a widget.
- Study notes: the key split is cached control state vs live DSP refresh. `comp_data_dirty` is the visible mechanism tying them together.

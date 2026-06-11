# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_command.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_command.c`
- Purpose: implements the newer packetized HFI v2 command path, including session open/close/start/stop/pause/resume/drain, config-property programming, PSC/property subscriptions, and buffer submission/release.
- Important symbols/config: port selection helpers, config setters (`iris_hfi_gen2_set_*`), subscription flows (`subscribe_change_param`, `subscribe_property`), buffer translation via `struct iris_hfi_buffer`, and command ops table wiring.
- Dependencies/integration: depends on packet builders in `iris_hfi_gen2_packet.c`, platform config-param arrays, instance encoder geometry fields, control-derived `fw_caps`, and common HFI ops ABI.
- Risks/study notes: gen2 stores subscription snapshots and replays them to OPSC, so stale cached values can desync with actual instance state; raw/bitstream resolution and crop logic differ by domain and rotation, making encoder orientation cases worth tracing carefully; `BUF_COMV` queueing implicitly programs `HFI_PROP_COMV_BUFFER_COUNT` first.

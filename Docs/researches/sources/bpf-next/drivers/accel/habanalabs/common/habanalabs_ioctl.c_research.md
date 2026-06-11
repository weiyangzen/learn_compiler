# Research: sources/bpf-next/drivers/accel/habanalabs/common/habanalabs_ioctl.c

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/habanalabs_ioctl.c`
- Purpose: implements INFO/DEBUG/control ioctl dispatch for compute and control devices, including user-copy marshalling and firmware-backed queries.
- Important symbols/config: large `HL_INFO_*` switch in `_hl_info_ioctl()`, `hl_debug_struct_size[]`, debug path `hl_debug_ioctl()`, control-device private ioctl table `hl_ioctls_control[]`, generic marshaller `_hl_ioctl()`.
- Dependencies: UAPI structs from `habanalabs_accel.h`, `copy_to_user`/`copy_from_user`, firmware helpers (`hl_fw_*`), ASIC callbacks (`get_events_stat`, `debug_coresight`, `is_device_idle`, `get_device_time`), eventfd, and captured error-info buffers on `hdev`.
- Integration role: INFO opcodes are split into those allowed even while the device is non-operational and those gated by `hl_device_operational()`. The control node reuses the same backend but blocks eventfd/event retrieval ops.
- Risks: many handlers trust user-provided output buffer size semantics and truncate silently; `send_fw_generic_request()` allows up to 1 MiB passthrough into firmware; `engine_status_info()` depends on ASIC code to fill `eng_data.actual_size` consistently. Error-event getters return success with zeroed output when no event is available, so callers must interpret “empty” carefully.
- Study notes: this file is mostly a catalog of externally visible telemetry. For ABI research, map each `HL_INFO_*` case to the returned structure and note which ones are available during reset/disable states.

# Research: sources/bpf-next/sound/soc/sof/ipc4-fw-reg.h

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-fw-reg.h`
- Purpose: ABI header for the firmware “fw registers” shared-memory layout used for timestamps, peak volume, LLP readings, ROM status, and per-core/per-pipeline status.
- Important symbols: `struct sof_ipc4_fw_registers` is the top-level layout; subrecords include `sof_ipc4_pipeline_registers`, `sof_ipc4_peak_volume_regs`, `sof_ipc4_llp_reading[_extended|_slot]`; `SOF_IPC4_FW_REGS_ABI_VER` gates compatibility checks.
- Dependencies/configuration: pure layout/macros header using kernel integer types and bit macros; all structs are `__packed __aligned(4)` so binary layout stability matters.
- Integration role: consumed by PCM delay/timestamp code and any mailbox readers that interpret `fw_info_box` / debug windows.
- Risks and study notes: array slot counts are compile-time ABI contracts; any FW/driver mismatch will silently misread mailbox data unless `abi_ver` is checked first; `SOF_IPC4_INVALID_STREAM_POSITION` is the sentinel to watch in timestamp logic.

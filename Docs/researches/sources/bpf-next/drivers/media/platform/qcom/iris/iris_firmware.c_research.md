# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_firmware.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_firmware.c`
- Purpose: loads Qualcomm MDT firmware into reserved memory, authenticates/resets the PAS, applies TZ content-protection ranges, and supports shutdown/remote-state toggling.
- Important symbols/config: `iris_load_fw_to_memory()` uses reserved-memory region `0`, `request_firmware()`, `qcom_mdt_get_size()`, `memremap()`, and `qcom_mdt_load()`; `iris_fw_load()` falls back from DT `firmware-name` to platform `fwname`.
- Dependencies/integration: tightly coupled to DT reserved memory, Qualcomm SCM/MDT APIs, and platform data fields like `pas_id` and `tz_cp_config_data`.
- Risks/study notes: load failure returns `-ENOMEM` even after non-memory errors in `iris_fw_load()`, which compresses error detail; security/protection sequencing matters because PAS auth happens before per-range `qcom_scm_mem_protect_video_var()` calls.

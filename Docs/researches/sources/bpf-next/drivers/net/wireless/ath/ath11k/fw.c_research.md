# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/fw.c

Source group: `group-002732-67f8b37f42f5`
Grouped report: `Docs/researches/groups/group-002732-67f8b37f42f5_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/fw.c`
- Purpose: firmware container loading/parsing for ath11k firmware API packaging.
- Important symbols/configuration: `ath11k_fw_request_firmware_api_n()` validates `ATH11K_FIRMWARE_MAGIC`, iterates firmware IEs, and records AMSS/M3 image pointers plus feature bits; `ath11k_fw_pre_init()` tries API2 (`firmware-2.bin`) first and falls back to API1 semantics by version flag only.
- Integration role: populates `ab->fw` fields used by later boot code, especially `fw`, `api_version`, `amss_data/amss_len`, `m3_data/m3_len`, and `fw_features`.
- Dependencies: firmware request/release helpers, core firmware wrapper `ath11k_core_firmware_request()`, debug logging, and `struct ath11k_fw_ie`/`ab->fw` layout from unseen core headers.
- Risks: parser trusts the IE framing once validated; unsupported/unknown IEs are only warned and skipped. `ath11k_fw_pre_init()` always returns `0`, so callers must inspect `ab->fw.api_version` rather than infer API2 success from return value.
- Study notes: the file is a simple container parser, not full firmware loading logic; focus on IE validation and pointer assignment semantics.

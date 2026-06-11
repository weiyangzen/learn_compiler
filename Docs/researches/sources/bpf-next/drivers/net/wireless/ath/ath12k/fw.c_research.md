# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/fw.c

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/fw.c`
- Purpose: firmware container parsing and feature/image discovery for ath12k firmware API files.
- Important symbols:
  - `ath12k_fw_request_firmware_api_n()`: loads a named firmware blob, verifies `ATH12K_FIRMWARE_MAGIC`, then parses aligned IE records.
  - handled IEs: timestamp, feature bitmap, AMSS, M3, AUX UC, dualmac AMSS.
  - `ath12k_fw_map()`: tries `firmware-2.bin`, falls back to API version 1 if missing or invalid.
  - `ath12k_fw_unmap()`: releases firmware and zeroes `ab->fw`.
  - `ath12k_fw_feature_supported()`: tests parsed feature bits.
- Dependencies: `core.h`, `debug.h`, firmware-loading helper `ath12k_core_firmware_request()`, firmware/IE constants from `fw.h`/`hw.h`.
- Integration role: boot-time loader/parser that populates pointers to firmware subimages and negotiated feature bits for later init paths.
- Risks:
  - parser trusts IE structure only after length checks; malformed blobs can still truncate discovery because unknown or oversized padded IEs stop the loop early;
  - `ath12k_fw_map()` treats any API-2 load failure as “use api 1”, so caller behavior depends on out-of-band defaults for API 1.
- Study notes: `ab->fw.*_data` pointers alias the loaded firmware blob; they are valid only until `ath12k_fw_unmap()`.

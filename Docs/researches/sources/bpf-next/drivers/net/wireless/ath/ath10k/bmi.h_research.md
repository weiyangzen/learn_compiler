# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/bmi.h

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/bmi.h`
- Purpose: BMI protocol definition header shared by ath10k boot code.
- Important symbols/config: command IDs (`enum bmi_cmd_id`), max transfer sizes, packed `struct bmi_cmd` and `union bmi_resp`, target-info structs, segmented-file metadata, timeout, and helper macros `ath10k_bmi_read32/write32`.
- Dependencies/integration: this is consumed by `bmi.c` and by broader ath10k boot code through exported function declarations. It depends on `core.h` for host-interest address helpers and ath10k state.
- ABI/binary-facing details: `struct bmi_cmd` uses a packed union with flexible payloads sized to `BMI_MAX_CMDBUF_SIZE`; response formats are likewise packed and on-wire little-endian. `struct ce_pipe_config` and `ce_service_to_pipe` are explicitly shared with firmware.
- Risks/study notes: several enum aliases intentionally reuse numeric values (`BMI_GET_TARGET_ID`/`BMI_GET_TARGET_INFO`, `READ_SOC_REGISTER`/`READ_SOC_WORD`). The BMI phase is a strict boot-time ABI; size/endian mismatches here would break firmware bring-up immediately.

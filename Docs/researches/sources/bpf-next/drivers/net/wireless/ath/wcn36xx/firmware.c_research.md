# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/firmware.c

Source group: `group-002767-97b2f1961065`
Grouped report: `Docs/researches/groups/group-002767-97b2f1961065_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/firmware.c`
- Purpose: minimal helpers for the firmware feature-capability bitmap and human-readable capability names.
- Important symbols/config: `wcn36xx_firmware_caps_names[]` uses designated initializers from enum values; `wcn36xx_firmware_{set,get,clear}_feat_caps()` treat capabilities as a 128-bit bitmap split into 32-bit words; `wcn36xx_firmware_get_cap_name()` converts enum IDs to strings for logging.
- Dependencies: includes `wcn36xx.h` for logging and common macros, and `firmware.h` for the capability enum. Uses `ARRAY_SIZE` and `-EINVAL`.
- Integration role: `main.c` calls `wcn36xx_smd_feature_caps_exchange()`, then uses `wcn36xx_firmware_get_feat_caps()` to gate scan offload and logs supported firmware features through `wcn36xx_feat_caps_info()`.
- Risks/study notes: the enum is sparse, but `get_cap_name()` only bounds-checks; unset holes in `wcn36xx_firmware_caps_names[]` can yield `NULL` rather than `"UNKNOWN"`. The API also assumes callers provide storage for four `u32` words, but that size is not encoded in the function signatures.

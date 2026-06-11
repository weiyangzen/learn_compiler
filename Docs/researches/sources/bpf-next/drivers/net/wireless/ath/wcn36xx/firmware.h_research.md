# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/firmware.h

Source group: `group-002767-97b2f1961065`
Grouped report: `Docs/researches/groups/group-002767-97b2f1961065_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/firmware.h`
- Purpose: shared feature-capability definitions for host/firmware negotiation.
- Important symbols/config: `enum wcn36xx_firmware_feat_caps` assigns stable numeric IDs to firmware features such as `SCAN_OFFLOAD`, `DOT11AC`, `WOW`, `NAN`, and `MEMORY_DUMP_SUPPORTED`; `MAX_FEATURE_SUPPORTED = 128` defines the bitmap width; function prototypes expose set/get/clear/name lookup helpers.
- Dependencies: relies on kernel integer types (`u32`) and is consumed by both core driver logic and SMD/HAL messaging code.
- Integration role: this is the type-safe front door for feature-cap exchange. `main.c` uses these identifiers for runtime capability gating instead of hardcoding firmware-version checks beyond the initial exclusion of `1.2.2.24`.
- Risks/study notes: enum values are intentionally non-contiguous (`49`, `51`, `52`, `58`, `60`, etc.), so any code that assumes dense numbering will break; callers must also remember that the protocol reserves 128 bits even though only a subset is currently named.

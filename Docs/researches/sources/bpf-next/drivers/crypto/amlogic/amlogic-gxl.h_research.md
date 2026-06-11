# Research: sources/bpf-next/drivers/crypto/amlogic/amlogic-gxl.h

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amlogic/amlogic-gxl.h`
Purpose: shared hardware/API header for the Meson GXL driver. Important symbols: descriptor control bits (`DESC_LAST`, `DESC_ENCRYPTION`, `DESC_OWN`), AES key mode constants, `struct meson_desc`, per-flow/per-device structs, request and TFM contexts, and `meson_alg_template` stats storage. Dependencies/integration: both GXL C files rely on this header’s descriptor layout and request context contract; fallback request embedding again requires the trailing `fallback_req` placement to remain stable. Risks/study notes: the descriptor format is partially reverse-engineered (“without datasheet, some are unknown”), so this header is the best map of inferred hardware behavior and a likely focal point for bring-up/debugging.

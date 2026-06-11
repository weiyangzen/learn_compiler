# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/cam.h

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/cam.h`
- Purpose: CAM-related constants and function declarations.
- Important symbols/configuration: `CAM_CONTENT_COUNT = 8`, `CFG_VALID`, default key/key-position constants, and the exported CAM management API.
- Dependencies/integration: small companion header for `cam.c`, used by security/key-management code.
- Risks: API exposes raw entry indices, algorithm IDs, and key buffers directly, so callers must supply hardware-valid values.
- Study notes: read this first if you only need the CAM API surface; read `cam.c` for the actual packing/programming rules.

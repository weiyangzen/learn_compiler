# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/boot_loader.h

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/boot_loader.h`
- Purpose: hardware/firmware ABI header for Sparrow boot-loader shared registers, exposing versioned register block layouts and shutdown-handshake bits.
- Important symbols/config: `struct bl_dedicated_registers_v1`, legacy `v0`, `BL_READY`, and `BL_SHUTDOWN_HS_*` helpers.
- Dependencies/integration: consumed by low-level init/recovery code that polls boot-loader state and reads RF/baseband/MAC/version metadata.
- Risks/study notes: every field is offset-sensitive and little-endian; version selection must match firmware expectations exactly, especially around added v1 fields like assert/shutdown registers.

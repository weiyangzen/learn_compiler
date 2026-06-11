# Research: sources/bpf-next/drivers/soundwire/amd_init.h

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/amd_init.h`
Purpose: small AMD init header exposing `amd_sdw_manager_start()` and a shared MMIO read-modify-write helper. Important symbols: `amd_sdw_manager_start()` declaration and inline `amd_updatel()`. Dependencies: `linux/soundwire/sdw_amd.h` for AMD manager types and ACP-related structures.

Integration role: shared between `amd_init.c` and `amd_manager.c` to avoid duplicating ACP register update logic. Study notes: `amd_updatel()` performs no locking by itself, so callers must provide any required serialization around shared ACP registers.

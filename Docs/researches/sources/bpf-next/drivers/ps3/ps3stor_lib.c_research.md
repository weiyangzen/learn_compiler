# Research: sources/bpf-next/drivers/ps3/ps3stor_lib.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ps3/ps3stor_lib.c`
Purpose: shared PS3 storage-bus setup/teardown and I/O helper library for storage drivers.

Important symbols/configuration: `ps3_flash_workaround` delays disk close while flash is open; `ps3stor_setup()` allocates IRQ/event/DMA plumbing and probes accessible regions; `ps3stor_read_write_sectors()` and `ps3stor_send_command()` wrap LV1 async operations with completion waiting.

Dependencies: uses hypervisor calls from `asm/lv1call.h`, PS3 storage structs/API from `asm/ps3stor.h`, DMA mapping, IRQ registration, and system-bus event ports.

Integration role: lower-level PS3 storage drivers are expected to provide a prepared `struct ps3_storage_device` with bounce buffer/region metadata, then call setup/teardown and the exported I/O helpers.

Risks: accessible-region probing issues real reads against every region; first accessible region wins even if multiple exist; `ps3stor_close_hv_device()` workaround intentionally defers resource release and could surprise teardown ordering; I/O helpers return `-1` for submission failure but LV1 status codes otherwise, so callers must distinguish conventions.

Study notes: the file is mostly lifecycle glue. The most PS3-specific logic is the flash/disk close workaround and region accessibility probe.

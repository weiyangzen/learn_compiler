# Research: sources/bpf-next/drivers/gpu/drm/radeon/kv_smc.c

Source group: `group-001779-ef5886337198`
Grouped report: `Docs/researches/groups/group-001779-ef5886337198_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/kv_smc.c`
- Purpose: low-level System Management Controller transport for KV DPM. It sends SMU messages, reads/writes SMU SRAM, and provides the byte-copy primitive used to populate firmware tables.
- Important symbols/configuration: `kv_notify_message_to_smu()` polls `SMC_RESP_0`; `kv_send_msg_to_smc_with_parameter()` writes `SMC_MSG_ARG_0` then sends a message; `kv_set_smc_sram_address()` validates 4-byte alignment and limit bounds; `kv_read_smc_sram_dword()` and `kv_copy_bytes_to_smc()` implement SRAM access; `kv_smc_dpm_enable()` and `kv_smc_bapm_enable()` are thin message wrappers.
- Dependencies/integration: uses register macros from `radeon.h`/`cikd.h` and message enums from `kv_dpm.h` via `ppsmc.h`. `kv_dpm.c` relies on these helpers for every SMU table upload and policy message.
- Risks: correctness depends on hardware-side response semantics; `kv_notify_message_to_smu()` treats only `0xFF` and `0xFE` as explicit failures and otherwise returns success once polling ends with non-`1` values not matched there. SRAM copy logic is subtle because SMU memory is treated as big-endian and unaligned writes are handled with read-modify-write; this is a likely source of corruption if reused incorrectly.
- Study notes: `kv_copy_bytes_to_smc()` is the most important routine here. Read it together with the `cpu_to_be*()` usage in `kv_dpm.c`; they form one endianness contract.

# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp.c`
Purpose: PSP/TA transport layer for loading/unloading the RAS TA, sending runtime TA commands, managing shared GPU memory, and writing PSP ring frames. Important symbols: `ras_psp_load_firmware`, `ras_psp_unload_firmware`, `ras_psp_trigger_error`, `ras_psp_query_address`, `send_psp_cmd`, `send_ras_ta_runtime_cmd`; depends on PSP sys hooks, GPU-memory alloc/free callbacks from `ras_core`, GFX subblock translation, and GPU reset locking; integration role is the secure command path for error injection and address translation; risks: `unload_ras_ta_firmware` unconditionally `kfree`s `ta_ctx->fw_bin.bin_addr` even though load takes a caller-provided pointer, creating an ownership/double-free hazard, and TA command success may be inferred after an ATHUB interrupt even when the returned TA response is intentionally ignored.

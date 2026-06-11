# Research: sources/bpf-next/drivers/input/touchscreen/goodix_fwupload.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/goodix_fwupload.c`
- Purpose: firmware upload and controller-request handling for Goodix parts that boot without persistent firmware/config.
- Important symbols: firmware image layout/checksum logic, upload-mode entry/startup helpers, `goodix_firmware_upload()`, request dispatcher `goodix_handle_fw_request()`, backup-reference preparation, and main-clock response generation.
- Dependencies/integration: called from `goodix.c` during probe, event polling, suspend, and config handling; uses register and state definitions from `goodix.h`.
- Risks/study notes: firmware size/layout is rigid; upload sequence writes large SRAM sections and depends on reset/IRQ-pin control being available; `goodix_save_bak_ref()` assumes backup-ref state is meaningfully initialized, which is worth auditing when no `BAK_REF` request occurred before suspend.

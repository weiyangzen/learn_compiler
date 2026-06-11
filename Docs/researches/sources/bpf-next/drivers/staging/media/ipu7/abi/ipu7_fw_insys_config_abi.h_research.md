# Research: sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_insys_config_abi.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_insys_config_abi.h`
- Purpose: ISYS subsystem configuration block passed to firmware at boot.
- Important symbols: `struct ipu7_insys_config` with `timeout_val_ms`, `logger_config`, and `wdt_config`.
- Dependencies: boot/config/isys ABI headers.
- Integration role: allocated and populated by `ipu7-fw-isys.c`, then referenced from the boot config via DMA address.
- Risks: no explicit packing here, so it relies on C layout matching firmware expectations established by included types.
- Study notes: in the visible driver path, only logger and watchdog fields are initialized.

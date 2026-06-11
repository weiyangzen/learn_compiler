# Research: sources/bpf-next/include/linux/psp-tee.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/psp-tee.h`
Purpose: AMD PSP Trusted Execution Environment command interface. It defines `enum tee_cmd_id` and exposes `psp_tee_process_cmd()` / `psp_check_tee_status()` when `CONFIG_CRYPTO_DEV_SP_PSP` is enabled, otherwise returning `-ENODEV`. Integration is another PSP mailbox-facing ABI; risk is that callers must treat device absence and timeout/busy failures as expected runtime outcomes.

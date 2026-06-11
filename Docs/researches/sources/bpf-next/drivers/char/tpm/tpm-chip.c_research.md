# Research: sources/bpf-next/drivers/char/tpm/tpm-chip.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm-chip.c`
- Core TPM device lifecycle manager: chip allocation, start/stop, registration, char-device publication, hwrng hookup, sysfs compatibility links, and unregister/shutdown cleanup.
- Key symbols: `tpm_chip_start()/stop()`, `tpm_try_get_ops()/tpm_put_ops()`, `tpm_chip_alloc()/tpmm_chip_alloc()`, `tpm_chip_bootstrap()`, `tpm_chip_register()/unregister()`, and global classes `tpm_class`/`tpmrm_class`.
- Dependencies: IDR device-number management, work-space initialization from `tpm2_init_space()`, eventlog/sysfs/PPI helpers, and optional TPM2 HMAC session teardown.
- Integration role: every transport/vendor driver eventually allocates a `tpm_chip` and calls `tpm_chip_register()` through this file.
- Risks/study notes: shutdown/unregister paths intentionally null `chip->ops` under `ops_sem`; any caller holding stale references would break badly, so the get/put ops protocol is central.

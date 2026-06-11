# Research: sources/bpf-next/drivers/char/tpm/tpm-sysfs.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm-sysfs.c`
- Builds TPM sysfs attribute groups, including TPM1 legacy attributes and TPM2 per-bank PCR directories.
- Key symbols: attribute show/store handlers (`pubek`, `pcrs`, `enabled`, `caps`, `cancel`, `timeouts`, `tpm_version_major`, `null_name`), macro-generated `pcr-<hash>` groups, and `tpm_sysfs_add_device()`.
- Dependencies: TPM1/TPM2 command helpers, `tpm_buf`, `struct tpm_chip` bank allocation info, and optional TPM2 HMAC state for `null_name`.
- Integration role: called before device registration so `chip->groups` is populated for the TPM class device.
- Risks/study notes: PCR sysfs files are pre-generated for 24 indices regardless of actual availability; missing PCRs fail at read time rather than being omitted.

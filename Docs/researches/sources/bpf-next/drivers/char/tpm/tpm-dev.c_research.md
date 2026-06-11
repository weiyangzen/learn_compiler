# Research: sources/bpf-next/drivers/char/tpm/tpm-dev.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm-dev.c`
- Thin wrapper exposing the legacy raw TPM char device file operations.
- Key symbols: `tpm_open()`, `tpm_release()`, and exported `tpm_fops`.
- Dependencies: common I/O logic from `tpm-dev-common.c` and `chip->is_open` bit serialization in `struct tpm_chip`.
- Integration role: binds `inode->i_cdev` back to the owning `tpm_chip`, enforces single-opener semantics, and delegates I/O to common helpers.
- Risks/study notes: only one process may own `/dev/tpmX` at a time; resource-manager devices are intentionally separate.

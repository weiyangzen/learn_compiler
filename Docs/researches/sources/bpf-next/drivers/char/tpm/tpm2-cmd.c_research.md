# Research: sources/bpf-next/drivers/char/tpm/tpm2-cmd.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm2-cmd.c`
- Implements TPM2 internal commands: timeout defaults, PCR read/extend, RNG, capability/property queries, protocol probing, command-attribute table loading, startup/selftest, bank discovery, and firmware-upgrade-mode detection.
- Key symbols: `tpm2_find_hash_alg()`, `tpm2_pcr_read()`, `tpm2_pcr_extend()`, `tpm2_get_random()`, `tpm2_get_tpm_pt()`, `tpm2_probe()`, `tpm2_get_pcr_allocation()`, `tpm2_get_cc_attrs_tbl()`, `tpm2_auto_startup()`.
- Dependencies: `tpm_buf`, TPM2 command constants/public header types, and optional HMAC session helpers; module param `disable_pcr_integrity` weakens authenticated PCR extend.
- Integration role: TPM2 half of the generic interface layer and prerequisite for TPM2 spaces/sessions/resource-manager behavior.
- Risks/study notes: many helpers return positive TPM RCs and only later normalize them; callers must preserve the TPM-vs-errno distinction carefully.

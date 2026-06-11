# Research: sources/bpf-next/drivers/char/tpm/tpm_svsm.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_svsm.c`
Purpose: AMD SEV-SNP SVSM vTPM driver using an SVSM-defined shared-buffer command ABI. Important symbols: `struct tpm_svsm_priv`, `tpm_svsm_send()`, probe-time `tpm2_probe()`, and `module_platform_driver_probe()`. Dependencies/integration: depends on `linux/tpm_svsm.h` buffer helpers plus `snp_svsm_vtpm_send_command()` from SEV support; uses an internal page-sized physically contiguous buffer because the SVSM ABI requires it. Risks/study notes: send path combines transmit and response parse in one op; remove path retrieves the chip via `platform_get_drvdata()`, so verify core registration actually sets platform drvdata as expected.

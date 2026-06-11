# Research: sources/bpf-next/drivers/char/tpm/tpm_tis_core.h

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis_core.h`
Purpose: shared register map, bit definitions, structs, and inline PHY accessors for TIS-based drivers. Important symbols: register macros (`TPM_ACCESS`, `TPM_STS`, `TPM_DATA_FIFO`, etc.), `struct tpm_tis_data`, `struct tpm_tis_phy_ops`, timeout constants, and flag bits such as `TPM_TIS_ITPM_WORKAROUND`. Dependencies/integration: this header is the contract between `tpm_tis_core` and each bus-specific transport. Risks/study notes: locality is encoded in register offsets; inline helpers hide endianness conversions, so PHY backends must present little-endian byte ordering correctly.

# Research: sources/bpf-next/drivers/char/tpm/tpm_tis.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis.c`
Purpose: generic MMIO TIS frontend that maps platform/PnP/ACPI resources onto `tpm_tis_core`. Important symbols: `struct tpm_tis_tcg_phy`, low-level MMIO byte/word helpers, ACPI TPM2 exclusion via `check_acpi_tpm2()`, module params `interrupts`, `itpm`, `force`, and init paths for PnP/platform/forced x86 device creation. Dependencies/integration: delegates all protocol logic to `tpm_tis_core`; only provides physical read/write ops and bus/resource discovery. Risks/study notes: ACPI gating intentionally defers non-memory-mapped TPM2 devices to other drivers; force-probe path can override firmware discovery and is x86-specific.

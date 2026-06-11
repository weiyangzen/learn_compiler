# Research: sources/bpf-next/arch/mips/include/asm/cdmm.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/cdmm.h`
Purpose: API for MIPS CDMM devices/drivers and a small early-console hook. Key symbols: `struct mips_cdmm_device`, `struct mips_cdmm_driver`, `mips_cdmm_phys_base()`, `mips_cdmm_early_probe()`, registration helpers/macros, `setup_early_fdc_console()`. Dependencies/integration: defines the driver-model contract for CDMM bus users. Risks/study: platforms must provide a valid 32KB-aligned CDMM physical base if bootloader setup is absent.

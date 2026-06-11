# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_micron.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_micron.c`
- Purpose/integration: Micron-specific support for ONFI read-retry and on-die ECC, including capability detection, OOB layout selection, read/write page overrides, and cleanup of manufacturer-private state.
- Important symbols/deps: `micron_nand_onfi_init()`, `micron_supports_on_die_ecc()`, `micron_nand_on_die_ecc_setup()`, `micron_nand_read_page_on_die_ecc()`, `micron_nand_write_page_on_die_ecc()`, `micron_fixup_onfi_param_page()`. Uses Micron vendor ONFI data, feature toggles for `ONFI_FEATURE_ON_DIE_ECC`, `nand_readid_op()`, `nand_status_op()`, raw/full-page ops, and custom OOB layouts for 4-bit vs 8-bit ECC.
- Risks/study notes: 4-bit on-die ECC recovery is expensive because it rereads the page raw and computes bitflips by comparing corrected vs raw data/OOB. Mandatory on-die ECC disables raw page access, and unsupported/forced combinations are rejected during `init`.

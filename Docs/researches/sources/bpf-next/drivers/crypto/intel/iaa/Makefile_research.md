# Research: sources/bpf-next/drivers/crypto/intel/iaa/Makefile

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/intel/iaa/Makefile`
Purpose: Kbuild rules for the IAA crypto driver.

Important symbols/configuration:
- Adds include path into `drivers/dma/idxd` and defines `DEFAULT_SYMBOL_NAMESPACE` as `"IDXD"`.
- Builds `iaa_crypto.o` from `iaa_crypto_main.o` and `iaa_crypto_comp_fixed.o`.
- Adds `iaa_crypto_stats.o` only when `CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS` is enabled.

Dependencies:
- Tight source-level dependency on internal `idxd` headers/symbol namespace.

Integration role:
- Packages the driver as a composite object and wires optional stats support.

Risks:
- The explicit include path signals reliance on non-UAPI internal `idxd` headers.

Study notes:
- The namespace define aligns with `MODULE_IMPORT_NS("IDXD")` in the main driver.

# Research: sources/bpf-next/drivers/crypto/chelsio/Makefile

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/chelsio/Makefile`
- Purpose: object list and include-path wiring for the Chelsio crypto driver build.
- Important symbols/configuration: `ccflags-y := -I $(srctree)/drivers/net/ethernet/chelsio/cxgb4` adds access to CXGB4 headers. `obj-$(CONFIG_CRYPTO_DEV_CHELSIO) += chcr.o` builds the composite module from `chcr_core.o` and `chcr_algo.o`.
- Integration role: ties the crypto driver to the network driver’s header surface and names the final module object.
- Risks: the explicit include path shows a direct source dependency on the CXGB4 tree; header layout changes there can break this driver’s build.
- Study notes: no conditional object split is present here; all feature selection is pushed up into Kconfig and the source files themselves.

# Research: sources/bpf-next/drivers/crypto/axis/Makefile

Source group: `group-001223-b194606069ed`
Grouped report: `Docs/researches/groups/group-001223-b194606069ed_research.md`

## `sources/bpf-next/drivers/crypto/axis/Makefile`
- Purpose: Kbuild entry for the Axis ARTPEC crypto driver.
- Important configuration: `obj-$(CONFIG_CRYPTO_DEV_ARTPEC6) := artpec6_crypto.o` means the single module/object is compiled only when that Kconfig symbol is enabled.
- Dependencies/integration: this Makefile contributes the driver into `drivers/crypto/axis`; there are no per-file flags or composite object lists here, so all functionality is concentrated in `artpec6_crypto.c`.
- Risks/study notes: build behavior is simple, but it also means variant support (ARTPEC6 vs ARTPEC7) is selected at runtime inside one source file, not by separate build targets.

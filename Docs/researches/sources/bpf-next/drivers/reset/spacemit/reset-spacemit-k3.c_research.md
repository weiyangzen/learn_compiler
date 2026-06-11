# Research: sources/bpf-next/drivers/reset/spacemit/reset-spacemit-k3.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/spacemit/reset-spacemit-k3.c`
- Purpose: SpacemiT K3 variant of the same auxiliary/regmap reset framework, covering `mpmu`, `apbc`, `apmu`, and `dciu`.
- Key symbols: K3-specific `ccu_reset_data` arrays and `K3_AUX_DEV_ID()` names like `"spacemit_ccu.k3-apmu-reset"`; many entries use deassert-mask-only semantics.
- Dependencies/integration: same common probe path and namespace import as K1, but with K3 syscon register constants and K3 reset binding enums.
- Risks/study notes: table density is high and spans CPU power/reset controls, I/O, display, PCIe, etc.; binding alignment and register constant provenance are the main review targets.

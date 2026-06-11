# Research: sources/bpf-next/include/linux/soc/brcmstb/brcmstb.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/brcmstb/brcmstb.h`
- Purpose: small helper API for Broadcom STB SoC ID/revision extraction and runtime SoC queries.
- Important symbols: inline `BRCM_ID()`/`BRCM_REV()`, plus `brcmstb_get_family_id()` and `brcmstb_get_product_id()` behind `CONFIG_SOC_BRCMSTB`.
- Dependencies/integration: consumers can compile unconditionally because disabled builds get zero-return stubs.
- Risks/study notes: `BRCM_ID()` has two decode paths based on `reg >> 28`, so callers must pass the raw register format expected by this helper.

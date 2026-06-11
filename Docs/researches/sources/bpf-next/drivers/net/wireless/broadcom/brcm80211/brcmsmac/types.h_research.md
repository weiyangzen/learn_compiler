# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/types.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/types.h`
- Purpose: base internal type/config header for brcmsmac, bundling board flags, supported core/PHY revision masks, revision-test macros, logging helpers, and forward declarations.
- Key symbols: board flag sets `BFL_*` / `BFL2_*`; compile-time support masks `D11CONF`, `NCONF`, `LCNCONF`, `SSLPNCONF`; revision predicates like `NREV_GE`, `D11REV_LT`, `PHYTYPE_IS`; `BRCMS_ISNPHY` / `BRCMS_PHY_11N_CAP`; `CEIL`.
- Dependencies/integration: included nearly everywhere in brcmsmac; bridges Linux types/IO and driver-specific compile-time hardware gating.
- Risks/study notes: `CONF_RANGE(config, low, hi)` uses `high` instead of `hi`, which is a visible typo/bug if this macro is ever used; revision macros mix compile-time masks with runtime values, so unsupported revisions can be compiled out in non-obvious ways.

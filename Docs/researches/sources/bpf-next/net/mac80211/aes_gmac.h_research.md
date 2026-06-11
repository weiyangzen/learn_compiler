# Research: sources/bpf-next/net/mac80211/aes_gmac.h

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/aes_gmac.h`
- Purpose: public header for GMAC-based BIP helpers.
- Important symbols/config: `GMAC_AAD_LEN`, `GMAC_NONCE_LEN`, and setup/compute/free declarations.
- Dependencies: `<linux/crypto.h>`.
- Integration role: local ABI for callers that need BIP-GMAC support.
- Risks/study notes: buffer ownership and nonce formatting rules are implicit and must be learned from `aes_gmac.c`.

# Research: sources/bpf-next/net/mac80211/aes_cmac.c

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/aes_cmac.c`
- Purpose: computes AES-128-CMAC MICs for 802.11w BIP, with beacon-specific masking rules.
- Important symbols: `ieee80211_aes_cmac()`, `AAD_LEN`, static `zero[]`. It initializes a CMAC context, feeds AAD, conditionally zeroes beacon timestamp bytes, appends zeroed MIC space, finalizes, then truncates to `mic_len`.
- Dependencies: `crypto/aes-cbc-macs.h`, `net/mac80211.h`, `key.h`, beacon detection via `ieee80211_is_beacon()`.
- Integration role: management frame integrity helper for BIP-CMAC paths; encapsulates exact hashing layout required by 802.11.
- Risks/study notes: subtracts `mic_len` from `data_len` and assumes beacon frames have at least 8 timestamp bytes; malformed lengths would underflow or mis-hash.

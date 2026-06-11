# Research: sources/bpf-next/net/mac80211/fils_aead.h

Source group: `group-004090-8b95087357ad`
Grouped report: `Docs/researches/groups/group-004090-8b95087357ad_research.md`

## `sources/bpf-next/net/mac80211/fils_aead.h`
Purpose: narrow public header for FILS AEAD helpers used by mac80211 association code.

Important symbols/configuration:
- Declares only:
  - `fils_encrypt_assoc_req(...)`
  - `fils_decrypt_assoc_resp(...)`

Dependencies:
- Relies on forward visibility of `struct sk_buff`, `struct ieee80211_sub_if_data`, and `struct ieee80211_mgd_assoc_data` from including contexts.

Integration role:
- Serves as the interface boundary between FILS AEAD implementation and MLME/association handling code elsewhere in mac80211.

Risks:
- No local type includes or inline documentation beyond function names, so correct use depends on callers already understanding frame layout and FILS state requirements.

Study notes:
- This header is intentionally minimal; almost all behavioral detail lives in `fils_aead.c`.

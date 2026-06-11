# Research: sources/bpf-next/net/mac80211/aead_api.h

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/aead_api.h`
- Purpose: small public header exposing the AEAD helper surface to local mac80211 crypto wrappers.
- Important symbols: declarations for transform setup/free and encrypt/decrypt helpers using raw `u8 *` buffers and caller-supplied AAD/nonces.
- Dependencies: `<crypto/aead.h>` and `<linux/crypto.h>`.
- Integration role: shared contract for `aes_ccm.h` and `aes_gcm.h`.
- Risks/study notes: thin API with little type safety; buffer layout conventions are implicit and learned from the wrappers/callers.

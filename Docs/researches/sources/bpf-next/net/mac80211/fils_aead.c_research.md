# Research: sources/bpf-next/net/mac80211/fils_aead.c

Source group: `group-004090-8b95087357ad`
Grouped report: `Docs/researches/groups/group-004090-8b95087357ad_research.md`

## `sources/bpf-next/net/mac80211/fils_aead.c`
Purpose: implements FILS AES-SIV protection for association request/response payload regions, specifically encrypting/decrypting bytes after the FILS Session element.

Important symbols/configuration:
- `gf_mulx()` performs GF(2^128) doubling on a 16-byte block.
- `aes_s2v()` computes the RFC5297-style synthetic IV using AES-CMAC over AAD vectors and plaintext.
- `aes_siv_encrypt()` / `aes_siv_decrypt()` split the KEK into `K1 || K2`, using `K1` for S2V and `K2` for `ctr(aes)`.
- Public entry points:
  - `fils_encrypt_assoc_req(struct sk_buff *skb, struct ieee80211_mgd_assoc_data *assoc_data)`
  - `fils_decrypt_assoc_resp(struct ieee80211_sub_if_data *sdata, u8 *frame, size_t *frame_len, struct ieee80211_mgd_assoc_data *assoc_data)`

Dependencies:
- Kernel crypto APIs: AES-CMAC helpers, skcipher CTR-AES, scatterlists.
- Management-frame layouts from `struct ieee80211_mgmt`.
- Association context from `ieee80211_mgd_assoc_data`, especially `fils_nonces`, `fils_kek`, `fils_kek_len`.
- `cfg80211_find_ext_elem()` to locate the FILS Session extended element.

Integration role:
- Builds AAD from MAC addresses, FILS nonces, and the unencrypted prefix of the (Re)Association frame through the FILS Session element.
- Request path grows the skb by `AES_BLOCK_SIZE` for the prepended synthetic IV.
- Response path decrypts in-place and shortens `*frame_len` by one block after successful authentication.

Risks:
- `aes_siv_decrypt()` assumes `iv_c_len >= AES_BLOCK_SIZE`; callers must validate first, and `fils_decrypt_assoc_resp()` does.
- Integrity check uses `memcmp()` rather than a constant-time comparison, which may be acceptable in kernel frame processing but is worth noting.
- The AAD ordering differs intentionally between request and response; mistakes in caller-side nonce/address setup would break interop.

Study notes:
- The comment “addr[] and len[] needs to have one extra slot at the end” is important: plaintext/output is appended as the final S2V element.
- CTR IV masking (`v[8] &= 0x7f; v[12] &= 0x7f`) follows AES-SIV counter construction requirements.

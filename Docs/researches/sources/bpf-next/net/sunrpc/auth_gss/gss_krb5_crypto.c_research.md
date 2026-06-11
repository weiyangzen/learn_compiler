# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_crypto.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_crypto.c`
- Purpose: Kerberos v2 crypto primitives for RPCSEC_GSS, including checksuming, CBC-CTS encrypt/decrypt helpers, AES/Camellia wrap/unwrap support, and RFC 8009 encrypt-then-MAC helpers.
- Important symbols/config:
  - `krb5_make_confounder()`: strong random confounder generation.
  - `gss_krb5_checksum()`: HMAC/CMAC over XDR payloads plus optional token header.
  - `krb5_cbc_cts_encrypt()/decrypt()`: block-mode helpers exposed for KUnit.
  - `gss_krb5_aes_encrypt()/decrypt()` and `krb5_etm_encrypt()/decrypt()`: higher-level enctype-specific payload transforms.
  - `xdr_extend_head()`: shifts XDR headroom, assuming `RPC_MAX_AUTH_SIZE` slack.
- Dependencies: kernel crypto API (`skcipher`, `ahash`), XDR buffer walking helpers, page/scatterlist handling, KUnit visibility.
- Integration role: mech-specific `encrypt`/`decrypt`/checksum functions referenced from `struct gss_krb5_enctype` in `gss_krb5_mech.c`, then reached through `gss_krb5_wrap_v2()` / `unwrap_v2()`.
- Risks:
  - Buffer/page manipulation is subtle; callers must provide scratch pages and sufficient head/tail slack.
  - Several helpers assume small residual CTS regions or at most four SG fragments.
  - Authentication failures are deliberately collapsed to GSS status codes, not raw crypto errno.
- Study notes: distinguish two schemes:
  - RFC 3962/6803 style: checksum plaintext, then encrypt.
  - RFC 8009 style: encrypt, then HMAC over IV|ciphertext.

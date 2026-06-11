# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_test.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_test.c`
- Purpose: KUnit coverage for Kerberos crypto/key-derivation primitives using RFC sample vectors and round-trip self-tests.
- Important symbols/config:
  - Parameterized test harness via `struct gss_krb5_test_param` and `KUNIT_ARRAY_PARAM`.
  - Suites cover RFC 3961 n-fold, RFC 3962 CTS encryption, RFC 6803 Camellia KDF/checksum/encryption, RFC 8009 AES/SHA2 KDF/checksum/encryption, plus generic encrypt/decrypt self-tests.
  - `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")` consumes symbols exported only for tests.
- Dependencies: KUnit, crypto API, internal exported helpers such as `gss_krb5_lookup_enctype`, `krb5_cbc_cts_encrypt`, `krb5_etm_checksum`.
- Integration role: validates ABI-relevant crypto behavior against published vectors; especially important for interoperability-sensitive code paths.
- Risks:
  - Coverage is strong for pure crypto primitives but does not exercise pipe upcalls, full RPC task flows, or multi-page XDR edge cases.
  - Some tests assume ASCII/plain byte-string semantics.
- Study notes: this file is the fastest route to understanding expected outputs of the low-level Kerberos helpers.

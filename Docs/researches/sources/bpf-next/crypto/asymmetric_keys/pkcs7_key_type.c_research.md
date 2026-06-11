# Research: sources/bpf-next/crypto/asymmetric_keys/pkcs7_key_type.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_key_type.c`
- Purpose: test-only key type that accepts PKCS#7-wrapped payloads, verifies the PKCS#7 signature, then exposes only the embedded content as a user key.
- Important symbols: module parameter `pkcs7_usage` selects `enum key_being_used_for`; `pkcs7_view_content()` temporarily swaps `prep->data`/`prep->datalen` and reuses `user_preparse()`; `pkcs7_preparse()` calls `verify_pkcs7_signature(..., VERIFY_USE_SECONDARY_KEYRING, usage, ...)`.
- Dependencies/integration: built behind `CONFIG_PKCS7_TEST_KEY`; reuses the generic user key type behavior (`user_free_preparse`, `user_destroy`, `user_read`) after verification succeeds.
- Risks: misuse of `pkcs7_usage` is rejected only at preparse time; this is explicitly for testing, so it should not be read as a general-purpose secure storage format.
- Study notes: the interesting pattern is “verify wrapper, then delegate payload handling to another key type preparse path.”

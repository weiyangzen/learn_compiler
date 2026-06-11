# Research: sources/bpf-next/crypto/asymmetric_keys/x509_loader.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/x509_loader.c`
- Purpose: bulk-loads a concatenated DER X.509 certificate list into a keyring as built-in asymmetric keys.
- Important symbols: `x509_load_certificate_list()` scans for DER SEQUENCE headers (`0x30 0x82`), computes each certificate length, and uses `key_create_or_update()` with `KEY_ALLOC_BUILT_IN | KEY_ALLOC_BYPASS_RESTRICTION`.
- Dependencies/integration: used by self-tests and likely other in-kernel certificate bundle loaders; relies on the asymmetric key type’s preparse path to parse certs.
- Risks: malformed input only logs and returns `0`, even on parse problems, so callers do not get a hard failure status here; only the simple long-form length encoding handled by the code is accepted.
- Study notes: this function is loader glue, not a certificate parser.

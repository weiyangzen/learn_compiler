# Research: sources/bpf-next/crypto/asymmetric_keys/restrict.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/restrict.c`
- Purpose: keyring restriction policies for asymmetric keys, covering certificate-signature chaining, CA-only filtering, digsig-only filtering, and explicit key-or-keyring anchoring.
- Important symbols: boot parameter parsing in `ca_keys_setup()` can force builtin-only or a specific CA key ID; `restrict_link_by_signature()` checks signer IDs against a trust keyring and optionally builtin constraints; `restrict_link_by_ca()` / `restrict_link_by_digsig()` enforce X.509 usage flags; `restrict_link_by_key_or_keyring*()` share `key_or_keyring_common()`.
- Dependencies/integration: consumes `asym_auth` signatures and `asym_crypto` public-key flags produced by the X.509 parser; used via restriction lookups in `asymmetric_type.c`.
- Risks: policy behavior varies with build-time configs and destination keyring description (`.secondary_trusted_keys` special case); the matching rules for signer IDs vs trusted asymmetric key IDs are subtle and asymmetric.
- Study notes: this file is primarily about admission control into keyrings, not general signature verification.

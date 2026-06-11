# Research: sources/bpf-next/crypto/asymmetric_keys/asymmetric_type.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/asymmetric_type.c`
- Purpose: implements the `"asymmetric"` key type, including parser registration, key lookup by IDs, preparsing, description, destruction, restrictions, and generic asymmetric operations.
- Important symbols: `find_asymmetric_key()` builds `id:` / `ex:` / `dn:` lookup strings for `keyring_search`; `asymmetric_key_generate_id()` concatenates binary blobs into IDs; `asymmetric_key_match_preparse()` installs custom comparators for ID-based searches; `key_type_asymmetric` wires the key-type methods together.
- Dependencies/integration: depends on parser modules via `register_asymmetric_key_parser()`, on subtype implementations via `struct asymmetric_key_subtype`, and on keyring restriction helpers like `restrict_link_by_builtin_trusted`.
- Risks: parser iteration is first-match/non-`-EBADMSG`, so parser ordering matters; matching semantics are subtle when two IDs are supplied; module ownership and subtype destruction must stay balanced across preparse/destroy paths.
- Study notes: this file is the control plane for asymmetric keys, while actual crypto is delegated to subtypes and parsers; reading `key_type_asymmetric` gives the subsystem entry points.

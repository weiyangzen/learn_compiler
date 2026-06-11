# Research: sources/bpf-next/crypto/asymmetric_keys/verify_pefile.h

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/verify_pefile.h`
- Purpose: local header for PE verification context and cross-file declarations.
- Important symbols: `struct pefile_context` stores PE layout facts plus Authenticode digest bytes/hash name; debug macros `kenter` / `kleave`; declaration for `mscode_parse()`.
- Dependencies/integration: shared between `verify_pefile.c` and `mscode_parser.c`.
- Risks: `digest` is dynamically allocated elsewhere and must be freed by the caller of the full verification path.
- Study notes: the context intentionally mixes parser-state and digest-state because the PKCS#7 callback populates fields needed later by the PE hasher.

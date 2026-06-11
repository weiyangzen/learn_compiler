# Research: sources/bpf-next/crypto/asymmetric_keys/Makefile

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/Makefile`
- Purpose: build map for the asymmetric key subsystem, parser-generated ASN.1 objects, and optional self-test / PE verification objects.
- Important structure: base `asymmetric_keys.o` aggregates `asymmetric_type.o`, `restrict.o`, `signature.o`; `public_key.o` is separate behind `CONFIG_ASYMMETRIC_PUBLIC_KEY_SUBTYPE`; X.509, PKCS#8, PKCS#7, and PE support each build their own composite objects.
- Dependencies/integration: explicit generated-header/object dependencies ensure ASN.1 compiler outputs (`*.asn1.c` / `*.asn1.h`) are built before parser objects; `clean-files` removes PKCS#8 generated ASN.1 artifacts.
- Risks: there is a likely typo/inconsistency in the PKCS#8 dependency line, `$(obj)/pkcs8-asn1.o`, whereas the rest of the file uses `pkcs8.asn1.o`; if real, that would affect generated-object dependency tracking.
- Study notes: useful for mapping configuration symbols to translation units before reading parser code.

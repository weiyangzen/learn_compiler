# Research: sources/bpf-next/lib/oid_registry.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/oid_registry.c`
Purpose: lookup, parse, and print ASN.1 object identifiers against a compiled-in registry.
Important symbols: `look_up_OID()` hashes raw OID bytes and binary-searches `oid_search_table`/`oid_index`/`oid_data` from included `oid_registry_data.c`; `parse_OID()` validates `ASN1_OID | len | data` framing; `sprint_oid()` renders dotted-decimal text from BER-style OID encoding.
Dependencies: generated/static registry data, ASN.1 constants, kernel formatting helpers.
Integration role: shared X.509/PKCS/ASN.1 support layer for components needing fast OID identification without string parsing.
Risks: `parse_OID()` only validates short-form length equality `v[1] == datasize - 2`; registry lookup returns `OID__NR` for unknown data and callers must treat that as “not found”; `sprint_oid()` returns `-EBADMSG` on malformed continuation bytes.
Study notes: the registry search is ordered by hash, then length, then reverse-byte lexical order; reverse comparison is deliberate because OIDs often differ near the tail.

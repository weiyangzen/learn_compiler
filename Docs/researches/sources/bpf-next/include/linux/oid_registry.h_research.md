# Research: sources/bpf-next/include/linux/oid_registry.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/oid_registry.h`
- Central enumeration of recognized ASN.1 OIDs plus lookup/formatting entry points.
- Important symbols/config: `enum OID` is the ABI surface; comments state its exact line formatting is consumed by `build_OID_registry.pl` to generate `look_up_OID()` data. Public helpers are `look_up_OID()`, `parse_OID()`, and `sprint_oid()`.
- Dependencies/integration: used by certificate, signature, PKCS, TPM, and authentication parsers that want symbolic IDs instead of raw BER/DER OIDs.
- Risks/study notes: the generated-data dependency means editing enum formatting is build-sensitive, not just style-sensitive. Unknown OIDs collapse to `OID__NR`, so callers must handle both recognized and unrecognized objects.

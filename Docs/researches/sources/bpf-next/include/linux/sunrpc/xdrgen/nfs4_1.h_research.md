# Research: sources/bpf-next/include/linux/sunrpc/xdrgen/nfs4_1.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/xdrgen/nfs4_1.h`
Purpose: generated XDR definitions for the visible NFSv4.1-related extension types and attributes in the referenced spec file. Important symbols/config: typedefs like `bitmap4`, `utf8string`, `nfstime4`, enums for open/share/delegation/ACL semantics, attribute IDs (`FATTR4_*`), and `NFS4_*_sz` size macros. Dependencies/integration: depends only on kernel types and xdrgen base defs; intended for code generated or handwritten against the same XDR spec. Risks/study notes: marked generated and manually immutable; many fields are variable-length so the `*_sz` macros are structural estimates, not full serialized lengths.

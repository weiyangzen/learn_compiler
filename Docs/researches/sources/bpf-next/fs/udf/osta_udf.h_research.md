# Research: sources/bpf-next/fs/udf/osta_udf.h

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/osta_udf.h`
- **Purpose:** UDF on-disk specification constants and packed structure layouts derived from OSTA UDF 2.60.
- **Key symbols:** Identifier strings such as `UDF_ID_COMPLIANT`, `UDF_ID_VIRTUAL`, `UDF_ID_METADATA`; suffix structs (`domainIdentSuffix`, `UDFIdentSuffix`); metadata/VAT/sparing partition maps; `logicalVolIntegrityDescImpUse`; `allocDescImpUse`; OS class/ID constants.
- **Dependencies / integration:** Included transitively through `udfdecl.h`; almost every UDF parser in this subset uses these layouts to interpret descriptor payloads and partition map contents.
- **Risks / study notes:** All structs are `__packed`, so field access must stay endian-aware and size-sensitive. This file is the spec map for mount-time parsers in `super.c` and address translation in `partition.c`.

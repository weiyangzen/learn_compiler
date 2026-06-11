# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-1-metadata-stream-parser.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-1-metadata-stream-parser.cpp`
Purpose: concrete parser for CTF 1/TSDL metadata streams, translating the legacy parser/original CTF IR into the newer internal CTF IR used elsewhere.

Important symbols/configuration:
- Conversion helpers map old IR enums to new enums: `dispBaseFromIrDispBase()`, `byteOrderFromOrigByteOrder()`, `roleFromOrigMeaning()`, `rolesFromOrigIntFc()`.
- `fcFromOrigFc(...)` overloads translate legacy integer/enum/float/struct/array/sequence/variant field classes.
- `_fieldLocFromOrigFieldPath()` converts old field paths to new `FieldLoc`; variant option names are intentionally skipped.
- `_parseSection()` decodes text, appends into the TSDL scanner/AST, runs semantic checks, generates original CTF IR, then calls `_tryTranslate()`.
- `_translateTraceCls()`, `_tryTranslateDataStreamCls()`, `_tryTranslateEventRecordCls()`, `_clkClsFromOrigClkCls()` progressively mirror legacy objects into the new internal IR.
- Static `parse()` provides a one-shot entry point.

Dependencies/integration:
- Uses scanner/generator utilities from the TSDL stack, stream decoder, old CTF IR structs, and the shared `MetadataStreamParser` base.
- Produces the same internal `TraceCls` model that the rest of the metadata pipeline finalizes and translates to libbabeltrace2.

Risks:
- Translation depends on legacy `is_translated` flags in original IR objects; incremental parsing correctness relies on those flags staying coherent.
- Some CTF 1 concepts are adapted heuristically, such as inferring roles from old “meaning” and treating trace UUID as metadata stream UUID.
- Field-path translation traverses old compound field classes by indices and assumes the original IR structure remains consistent with those indices.

Study notes:
- This file is the compatibility bridge from the old TSDL parser to the newer shared metadata machinery.
- To understand CTF 1 support end-to-end, pair this with `metadata-stream-parser.cpp` rather than reading it in isolation.

# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/val-req.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/val-req.cpp`
Purpose: main schema/semantic validator for CTF 2 JSON fragments and field classes, built as a large composition of `bt2c::JsonValReq` subclasses.

Important symbols/configuration:
- Scalar/value validators: `AlignValReq`, `ByteOrderValReq`, `BitOrderValReq`, `UuidValReq`, `FieldLocValReq`, `TraceEnvValReq`, `ExtValReq`, `RolesValReq`, `ClkClsOriginValReq`.
- Field-class validators: `FcValReq` base plus concrete validators for bit arrays, integers, strings, blobs, structs, arrays, optionals, variants.
- Recursive composition: `AnyFullBlownFcValReq` plus `AnyFcValReqWrapper` supports nested field classes and alias references.
- Fragment validators: `PreambleFragmentValReq`, `FcAliasFragmentValReq`, `TraceClsFragmentValReq`, `ClkClsFragmentValReq`, `DataStreamClsFragmentValReq`, `EventRecordClsFragmentValReq`.
- Top-level dispatcher: `internal::Ctf2JsonAnyFragmentValReqImpl`.

Dependencies/integration:
- Built on `bt2c::JsonValReq`/`JsonObjValReq`/`JsonArrayValReq`.
- Uses `jsonstr::*` constants extensively as the effective schema.
- Feeds the CTF 2 metadata-stream parser by validating fragment structure before IR construction.

Risks:
- Very large hand-written schema surface; adding new fragment or field-class types requires updating type dispatch tables and property requirements in multiple places.
- Some checks are intentionally deferred: key-field validity, relative field locations, field roles, and variant-option range overlap are not fully validated here.
- `ClkOriginObjValReq::shared()` appears to construct `ClkOffsetValReq` instead of `ClkOriginObjValReq`; if not a transcription artifact elsewhere, that is a likely bug.

Study notes:
- This file is the authoritative JSON contract for supported CTF 2 metadata.
- Error handling is layered carefully so failures report both local property issues and enclosing object type context.

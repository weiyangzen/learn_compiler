# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/ctf-ir.cpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/ctf-ir.cpp`
- Purpose: Implements source-specific CTF IR factories and mixin glue on top of the common `ctf::ir` API.
- Important symbols: `createFieldLoc()`, the `createFixedLen*` / `createVarLen*` / `create*StrFc` / `create*BlobFc` / `create*ArrayFc` / `createStructFc` / `createOptionalFc` / `createVariantFc` / `create*Cls` factory family, plus mixin methods like `ClkClsMixin::sharedLibCls()` and `TraceClsMixin::sharedLibCls()`.
- Dependencies: Depends on `ctf-ir.hpp`, common IR templates, `bt2` shared-class wrappers, and `bt_common_abort`.
- Integration role: Converts parsed metadata properties into specialized IR nodes whose `FcDeepType` encodes decoder-relevant details such as byte order, bit-order reversal, standard widths, roles, and metadata-stream UUID semantics.
- Risks: The deep-type selection logic is duplicated across many nested switch trees; adding a new encoding/role/width variant requires updates in multiple places. “Impossible” states call `bt_common_abort()`, so missed validation upstream can become process aborts.
- Study notes: `isStdBitArrayFc()` is the key classifier for optimized fixed-width paths. Static BLOB/array metadata-stream UUID behavior is represented in deep type, not via extra runtime state in the factory bodies.

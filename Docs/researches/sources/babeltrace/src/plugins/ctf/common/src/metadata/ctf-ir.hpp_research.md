# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/ctf-ir.hpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/ctf-ir.hpp`
- Purpose: Declares the source-component-specific CTF IR surface, especially the `FcDeepType` enum and mixins that augment common IR nodes with decoder/runtime metadata.
- Important symbols: `FcDeepType` (large enum encoding optimized decode cases), `KeyValSavingIndexes`, `FcSet`, mixins `FieldLocMixin`, `FcMixin`, `KeyFcMixin`, `DependentFcMixin`, `TraceClsMixin`, `ClkClsMixin`, the `CtfIrMixins` bundle, and the alias layer (`using FixedLenUIntFc = ...`, etc.).
- Dependencies: Builds on `cpp-common/bt2/trace-ir.hpp`, `bt2c::observable`, `bt2c::text-loc`, `wise-enum`, and the shared common IR header `../../metadata/ctf-ir.hpp`.
- Integration role: This header is the bridge between parsed metadata and the decoder state machine. `FcDeepType` lets decoders dispatch on a single value instead of recomputing byte order, width, or save-value requirements dynamically.
- Risks: `KeyFcMixin::addKeyValSavingIndex()` mutates `_mDeepType` through a massive switch; if a new deep type is added and not mapped here, saved-key behavior silently stops upgrading. `DependentFcMixin` explicitly warns that `savedKeyValIndex()`/`keyFcs()` mutations are unsafe if clones may still happen.
- Study notes: `TraceClsMixin` tracks `savedKeyValCount()` and exposes an observable so runtime components can resize/save-key storage when metadata analysis changes requirements.

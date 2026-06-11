# Research: sources/babeltrace/src/plugins/ctf/common/src/item-seq/item.hpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/item.hpp`
- Purpose: Defines the item-sequence object model emitted by `ItemSeqIter`: packet/scope/event delimiters, metadata items, numeric field values, raw byte spans, and composite-field begin/end markers.
- Important symbols: `Item::Type` is a large `WISE_ENUM` covering all runtime item kinds; `Item::accept(ItemVisitor&)` is the main dynamic-dispatch hook; `isX()`/`asX()` provide fast type tests and unchecked casts; `FieldItem`, `NumberFieldItem`, `ArrayFieldBeginItem`, `BlobFieldBeginItem`, `VariantFieldBeginItem`, and `OptionalFieldBeginItem` form the reusable hierarchy for decoded field instances.
- Dependencies: Tied directly to source-side CTF IR types from `metadata/ctf-ir.hpp` (`Fc`, `DataStreamCls`, `EventRecordCls`, `Scope`, role-bearing field classes), `bt2c::DataLen`, `bt2c::Uuid`, and `ItemVisitor`. Most concrete items are `friend class ItemSeqIter`, so construction/mutation is intentionally centralized in the iterator/decoder.
- Integration role: This is the ABI for downstream consumers of decoded CTF content. Packet header/context, event record metadata, composite boundaries, and raw payload bytes are all normalized into a single visitor-friendly stream.
- Risks: `asX()` methods are plain `static_cast`s with no runtime check, so callers must guard with `type()`/`isX()` or use the visitor path. `FieldItem::cls()` dereferences `_mCls` unconditionally. `RawDataItem` is a zero-copy view over medium-owned data, so lifetime depends on the backing `Buf`.
- Study notes: The templated `cls()` methods in `VariantFieldWithIntSelBeginItem`, `VariantFieldWithIntSelEndItem`, `OptionalFieldWithIntSelBeginItem`, and `OptionalFieldWithIntSelEndItem` visibly recurse on `this->cls()` instead of delegating to a base implementation; as written, those accessors look buggy. Comments also still mention `StrFieldSubstrItem`, while visible string/BLOB payload transport is `RawDataItem`.

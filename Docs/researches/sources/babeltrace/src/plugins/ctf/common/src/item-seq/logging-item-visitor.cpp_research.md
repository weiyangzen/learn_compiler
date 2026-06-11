# Research: sources/babeltrace/src/plugins/ctf/common/src/item-seq/logging-item-visitor.cpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/logging-item-visitor.cpp`
- Purpose: Implements a trace-level diagnostic visitor that formats item-specific details into structured log messages.
- Important symbols: `LoggingItemVisitor::visit(...)` overloads for selected item types; helper functions such as `appendField()`, `appendDataLenBitsField()`, `tryAppendClsIdentity()`, `appendFixedLenBitArrayFieldItemFields()`, and `appendIntFieldItemVal()` centralize formatting policy; `_log()` emits `"type=..."` plus per-item extras.
- Dependencies: Uses `fmt`, `wise_enum::to_string`, `bt2c::Logger`, `BT_CPPLOGT`, `bt_common_abort`, and field metadata from `item.hpp`/`ctf-ir.hpp`.
- Integration role: Intended for decoder/iterator tracing when `_mLogger.wouldLogT()` is true, giving visibility into parsed packet structure, field lengths, roles, selectors, and class identity.
- Risks: `visit(const RawDataItem&)` labels the dump `first-bytes`, but it logs the entire buffer slice, which can produce noisy logs for large payloads. Integer formatting aborts on an unexpected `DispBase`, so enum drift becomes fatal here instead of degraded logging.
- Study notes: Only some item types have specialized formatting; everything else falls back to `visit(const Item&)`, which logs just the item type. Class identity logging is limited to classes exposing `id/ns/name/uid`.

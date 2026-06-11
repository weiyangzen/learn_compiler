# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/val-req.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/val-req.hpp`
Purpose: public declarations for reusable CTF 2 JSON validators.

Important symbols/configuration:
- `Ctf2JsonIntRangeValReq<JsonIntValReqT>` validates 2-element ranges with mixed signed/unsigned ordering rules.
- `Ctf2JsonIntRangeSetValReqBase<JsonIntValReqT>` validates non-empty arrays of ranges.
- `Ctf2JsonAnyFragmentValReq` is the external top-level fragment validator with PIMPL.

Dependencies/integration:
- Used by `val-req.cpp` and presumably higher-level CTF 2 parsing entry points.
- Builds on `bt2c::JsonValReq` and `bt2c::Error`.

Risks/study notes:
- The range truth table is important: mixed signed/unsigned bounds are legal in some cases and rejected in others.
- Header documents the deliberate validation gaps that later passes must fill.

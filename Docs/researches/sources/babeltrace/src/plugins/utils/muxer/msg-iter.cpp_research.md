# Research: sources/babeltrace/src/plugins/utils/muxer/msg-iter.cpp

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/plugins/utils/muxer/msg-iter.cpp`
- Purpose: implements the muxer’s output iterator, merging multiple upstream iterators into one ordered stream.
- Important symbols/config: constructor builds one `UpstreamMsgIter` per connected input and sets `canSeekForward`; `_next()` drains a priority heap of current upstream messages; `_ensureFullHeap()` reloads iterators that temporarily left the heap; `_canSeekBeginning()`/`_seekBeginning()` coordinate seek support; `_validateMsgClkCls()` enforces cross-stream clock-correlation rules.
- Dependencies: Babeltrace C++ wrappers, GLib branch hints, `fmt`, `plugins/common/muxing/muxing.hpp`, clock-correlation validator, `UpstreamMsgIter`.
- Integration role: core muxing algorithm for `flt.utils.muxer`, deciding global order and surfacing clock incompatibility as `bt2::Error`.
- Risks: ordering falls back to `common_muxing_compare_messages()` when timestamps are absent/equal, so semantics depend on that external comparator. `_next()` rethrows `TryAgain` after moving an iterator to reload state, so callers must tolerate partial progress semantics. Clock-class validation only runs on stream-beginning and inactivity messages, relying on stream-wide invariants.
- Study notes: heap comparator defines “greatest” as oldest message to match `PrioHeap::top()`. Read together with `upstream-msg-iter.*` for lifecycle guarantees.

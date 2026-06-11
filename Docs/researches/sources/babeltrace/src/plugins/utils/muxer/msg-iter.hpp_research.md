# Research: sources/babeltrace/src/plugins/utils/muxer/msg-iter.hpp

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/plugins/utils/muxer/msg-iter.hpp`
- Purpose: declares muxer message iterator state and helper comparator.
- Important symbols/config: `_HeapComparator`, `_mUpstreamMsgIters`, `_mHeap`, `_mUpstreamMsgItersToReload`, `_mClkCorrValidator`, and private overrides `_next()`, `_seekBeginning()`, `_canSeekBeginning()`.
- Dependencies: Babeltrace C++ iterator/config wrappers, priority heap helper, muxing comparator, clock-correlation validator, `UpstreamMsgIter`.
- Integration role: central in-memory model for muxing state machine.
- Risks: multiple containers point at the same owned `UpstreamMsgIter` objects, so invariants about membership and reload state matter.
- Study notes: comments are strong here; they document ownership/state partitioning clearly.

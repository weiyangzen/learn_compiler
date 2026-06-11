# Research: sources/babeltrace/src/plugins/utils/muxer/upstream-msg-iter.hpp

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/plugins/utils/muxer/upstream-msg-iter.hpp`
- Purpose: declares the upstream-iterator wrapper API and invariants.
- Important symbols/config: `ReloadStatus`, `msg()`, `msgTs()`, `discard()`, `reload()`, `seekBeginning()`, storage for optional current batch and timestamp, debug-only `_mDiscardRequired`.
- Dependencies: message-array/message-iterator C++ wrappers, logger, `<optional>`, `<memory>`.
- Integration role: small state machine consumed by `MsgIter`.
- Risks: public methods are correctness-sensitive; callers must obey the documented sequencing around `discard()`, `reload()`, and `seekBeginning()`.
- Study notes: header comments are effectively the contract for muxer correctness.

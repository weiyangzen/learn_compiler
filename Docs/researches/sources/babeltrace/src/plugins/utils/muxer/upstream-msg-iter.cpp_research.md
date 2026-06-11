# Research: sources/babeltrace/src/plugins/utils/muxer/upstream-msg-iter.cpp

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/plugins/utils/muxer/upstream-msg-iter.cpp`
- Purpose: wraps one upstream Babeltrace message iterator, batching upstream arrays and exposing one current message plus cached timestamp.
- Important symbols/config: constructor, `reload()`, `_tryGetNewMsgs()`, `seekBeginning()`, `canSeekBeginning()`, `canSeekForward()`, and local `msgCs()` helper that extracts the relevant clock snapshot depending on message type.
- Dependencies: Babeltrace C++ wrappers, optional borrowed-object helper, `fmt`, GLib hints, logger support.
- Integration role: normalization layer between raw upstream iterator batches and muxer heap logic.
- Risks: unknown/new message types in `msgCs()` abort. Timestamp caching depends on `nsFromOrigin()` being valid for each supported snapshot source. `reload()` requires strict `discard()` discipline, enforced only by debug assertions.
- Study notes: the wrapper deliberately defers first `next()` call until `reload()` to avoid constructor exceptions.

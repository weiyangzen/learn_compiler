# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-1-metadata-stream-parser.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-1-metadata-stream-parser.hpp`
Declares `ctf::src::Ctf1MetadataStreamParser`, the CTF 1 TSDL entry point that decodes packetized/plain metadata, feeds the legacy AST scanner/generator, and translates legacy `ctf_trace_class` output to the newer `ctf::src` IR. Important symbols are `parseSection()` via `_parseSection()`, static `parse()`, the `_fcFromOrigFc()` overload set, `_tryTranslate*()` helpers, `_mOrigCtfIrGenerator`, `_mScanner`, `_mStreamDecoder`, and `_mClkClsMap`; the design explicitly supports incremental parsing and partial translation via `is_translated` flags. Main risks/study points: mixed legacy/new IR state, context-sensitive field-class translation through `_mFcTranslationCtx`, and lifetime coupling in `_fileUpFromStr()` because the backing string must stay alive.

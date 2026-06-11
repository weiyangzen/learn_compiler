# Research: sources/bcc/examples/lua/uprobe-tailkt.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/uprobe-tailkt.lua`
- Purpose: traces Kyoto Tycoon key operations by attaching to a specific C++ mangled symbol with key filtering.
- Key symbols/config: CLI accepts `get|set|any` and optional key pattern; probe inspects `parm2/parm3/parm5` to read key buffer, key length, and writable flag.
- Integration/risk/study notes: ABI assumptions are spelled out in comments; coupling to one exact function signature and path (`/usr/local/bin/ktserver`) makes this fragile across builds.

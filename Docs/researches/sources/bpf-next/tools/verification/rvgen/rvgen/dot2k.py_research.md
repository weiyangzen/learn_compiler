# Research: sources/bpf-next/tools/verification/rvgen/rvgen/dot2k.py

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/dot2k.py`
**Purpose:** kernel monitor generator layered on `Dot2c`, emitting monitor skeletons, tracepoint hooks, and hybrid-automata helpers. **Important symbols:** `dot2k`, subclasses `da2k` and `ha2k`, monitor-type helpers, tracepoint skeleton generation, hybrid constraint parsing and code emission in `ha2k`. **Dependencies/integration:** combines `Monitor` templates with parsed automata to generate kernel RV monitor sources. **Risks/study notes:** the visible `ha2k` code contains multiple malformed f-strings using nested double quotes like `{rule["env"]}`, which makes this file syntactically invalid as written; many generated sections intentionally contain `XXX` placeholders and are not production-complete without manual edits.

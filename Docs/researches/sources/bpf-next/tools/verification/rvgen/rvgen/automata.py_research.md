# Research: sources/bpf-next/tools/verification/rvgen/rvgen/automata.py

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/automata.py`
**Purpose:** parses DOT automata into structured state/event/constraint data for code generation. **Important symbols:** `AutomataError`, key types `_StateConstraintKey`/`_EventConstraintKey`, regexes `constraint_rule` and `constraint_reset`, parsing pipeline in `__init__`, matrix builder `__create_matrix()`, start-event analysis `__store_init_events()`. **Dependencies/integration:** base class for `dot2c` and `dot2k`. **Risks/study notes:** parser is intentionally format-constrained and split-based, so noncanonical DOT layout or quoting can break it; global assumptions such as one initial state and limited constraint forms are hard-coded.

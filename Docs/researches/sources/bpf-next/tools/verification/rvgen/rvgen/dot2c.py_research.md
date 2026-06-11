# Research: sources/bpf-next/tools/verification/rvgen/rvgen/dot2c.py

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/dot2c.py`
**Purpose:** converts parsed automata into C enums, tables, and a static automaton descriptor. **Important symbols:** `Dot2c`, enum/struct naming fields, `format_*` emitters, `get_minimun_type()`, `format_model()`, `print_model_classic()`. **Dependencies/integration:** builds directly on `Automata` and is reused by kernel-oriented generators. **Risks/study notes:** generated identifiers come straight from parsed model names/events and therefore assume valid/sanitized C identifiers upstream; emitted table size and chosen integer type are state-count dependent.

# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/trace.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/trace.h`
- **Purpose:** Declares trace events for ATU and VTU violation reporting.
- **Key symbols:** Event classes `mv88e6xxx_atu_violation` and `mv88e6xxx_vtu_violation`, plus concrete events for member/miss/full violations.
- **Dependencies/integration:** Uses kernel tracepoint macros, `dev_name()`, MAC formatting (`%pM`), and local `TRACE_INCLUDE_PATH .` convention.
- **Risks:** Trace ABI is source-defined here; field names/types become the stable event payload shape for tooling.
- **Study notes:** Useful for correlating runtime violation handling with switchdev code and interrupt paths elsewhere.

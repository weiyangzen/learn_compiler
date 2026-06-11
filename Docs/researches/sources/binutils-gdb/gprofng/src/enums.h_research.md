# Research: sources/binutils-gdb/gprofng/src/enums.h

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/enums.h`
This header groups many cross-cutting analyzer/UI enums: command status, library expansion, metric/value display modes, comparison modes, presentation units, message severity, and view/tab identifiers. Notable integration points are `CompCom`, which intentionally avoids colliding with `CCMV_*` bits from `comp_com.h`, and comments stating some enums must stay synchronized with Java code. Dependencies include `comp_com.h`, and several values are clearly part of user-visible behavior or persisted settings. Risks are silent cross-language drift and overloaded enums that mix UI concepts, storage semantics, and analysis modes in one place.

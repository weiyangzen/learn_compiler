# Research: sources/babeltrace/tests/lib/conds/clk-cls-compat-postconds-triggers.cpp

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/lib/conds/clk-cls-compat-postconds-triggers.cpp`
- Purpose: generates condition-trigger cases that intentionally violate clock-class compatibility postconditions.
- Key symbols/config: `ClockClsCompatRunIn` is a `RunIn` subclass producing two messages from combinations of `StreamBeg` and `MsgIterInactivity`; `CreateClockCls` closures build clock classes with different origin/identity properties; `addClkClsCompatTriggers()` enumerates all valid message-type combinations and attaches condition IDs per MIP version.
- Dependencies/integration/risks: depends on `RunIn`, `bt2` C++ wrappers, `fmt`, shared UUID constants, and helper `forEachMipVersion()`. Key study point is API drift across MIP 0 vs 1+: MIP 0 uses `uuid`, while later MIPs use `(namespace, name, uid)` identity semantics.

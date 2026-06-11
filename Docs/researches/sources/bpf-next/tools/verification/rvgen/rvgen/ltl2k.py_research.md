# Research: sources/bpf-next/tools/verification/rvgen/rvgen/ltl2k.py

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/ltl2k.py`
Generates kernel C monitor code from the Büchi automaton built by `ltl2ba`, as a `generator.Monitor` subclass for `per_task` LTL monitors. Important symbols are `break_long_line()`, `build_condition_string()`, `abbreviate_atoms()`, and the `_fill_*` methods that emit enums, atom fetch code, start-state logic, and transition logic. It depends on `Path`, local `generator`, `ltl2ba`, and `AutomataError`; notable risks are placeholder/manual tracepoint stubs, approximate line wrapping, and a visible typo in `fill_tracepoint_detach_helper()` (`handle_sample_event` vs `handle_example_event`).

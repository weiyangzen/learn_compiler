# Research: sources/bpftrace/src/output/json.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/json.h`
- Purpose: declares `JsonOutput`.
- Important symbols: overrides every `Output` event channel, including testing and benchmarking hooks.
- Dependencies: `output/output.h`, `<iostream>`.
- Integration role: public backend interface used when CLI selects JSON output.
- Risks: output stream ownership is external; caller must keep `out_` alive.
- Study notes: constructor defaults to `std::cout`, matching text backend behavior.

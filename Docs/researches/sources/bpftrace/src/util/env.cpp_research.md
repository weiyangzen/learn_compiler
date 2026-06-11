# Research: sources/bpftrace/src/util/env.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/env.cpp`
Parses environment variables into `uint64_t` or boolean values and forwards them through callbacks, throwing `FatalUserException` on invalid content. It depends on standard parsing and exception helpers. Integration role: late-bound config/env overrides. Risk: `get_uint64_env_var()` rejects parse failures but its message also claims zero is invalid even though the code only rejects failed extraction.

# Research: sources/bpftrace/src/usyms.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/usyms.cpp`
Implements user-space symbol caching and resolution via either BCC or Blazesym, including pre-caching modes (`per_program`, `per_pid`, `none`), string formatting for perf/non-perf output, inline frame handling, and lifecycle cleanup of symbolizer/symcache state. It depends on `Config`, BCC/Blazesym C APIs, process enumeration helpers, ELF symbol table loading, and scope guards. Integration-wise, this backs `usym`/user-stack resolution during formatted output and probe handling. Risks: behavior differs materially between BCC and Blazesym backends; per-program caching only makes sense without ASLR for executable-only fallback; BCC demangling ownership is worked around with a hack that assumes BCC internals remain stable.

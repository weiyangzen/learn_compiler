# Research: sources/bpf-next/tools/perf/util/smt.h

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/smt.h`
- Purpose: declares the SMT/core-wide helpers and documents their intended semantics.
- Important symbols/config: `bool smt_on(void);` and `bool core_wide(bool system_wide, const char *user_requested_cpu_list);`.
- Dependencies: none beyond basic boolean type from included compilation context.
- Integration role: lightweight public interface for code that needs topology-aware recording decisions without depending directly on sysfs/topology internals.
- Risks: interface is simple but hides caching and topology assumptions from callers; CPU-list interpretation is delegated entirely to the implementation helpers.
- Study notes: comments here match the `smt.c` behavior closely, so this header is a good quick reference before reading the implementation.

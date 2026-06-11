# Research: sources/bcc/src/cc/common.h

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/common.h`
- Purpose: declarations for common utilities plus a `make_unique` compatibility shim for pre-C++14 builds.
- Important symbols/configuration: fallback template `make_unique`, CPU query functions, `get_pid_exe`, tracefs helpers, and `parse_tracepoint`.
- Dependencies/integration: lightweight header used across the C++ codebase for small shared helpers without pulling in full implementation details.
- Risks: declares `parse_tracepoint(std::istream&)` without including or forward-declaring `<istream>`, so successful compilation depends on transitive includes elsewhere.
- Study notes: this header is intentionally small; the most interesting part is the portability shim for `make_unique`, which avoids requiring newer standard library support.

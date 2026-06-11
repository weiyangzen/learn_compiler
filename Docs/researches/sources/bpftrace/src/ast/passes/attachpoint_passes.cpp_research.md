# Research: sources/bpftrace/src/ast/passes/attachpoint_passes.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/attachpoint_passes.cpp`
- Purpose: parses raw attach-point strings into structured `AttachPoint` fields, validates probe-type-specific constraints, resolves some targets eagerly, and provides the parse/check passes.
- Important symbols/config: `AttachPointChecker` contains most semantic validation by provider; `AttachPointParser` handles lexing by `:`/`@`, positional parameter substitution (`$N`), probe-type wildcard expansion, and per-provider parsers such as `kprobe_parser`, `uprobe_parser`, `usdt_parser`, `fentry_parser`, `iter_parser`, `raw_tracepoint_parser`; several behaviors depend on `safe_mode_`, `missing_probes`, PID context, BTF availability, DWARF, and architecture watchpoint capabilities.
- Dependencies: `BPFtrace`, `FunctionInfo`, `ProbeMatcher`, user/kernel symbol info, DWARF/BCC helpers, filesystem/path helpers, wildcard/string/int parsing utilities, architecture helpers.
- Integration role: this is the front door from textual probe specifiers into normalized AST attach-point data. It also performs early path/module resolution, duplicate TEST/BENCH name detection, and some listing-oriented wildcard expansion.
- Risks: parsing is stateful and highly provider-specific; some errors become warnings or skips depending on `ignore_invalid`, `missing_probes`, and `safe_mode_`; wildcard probe-type expansion may replace one attach point with many; source-location uprobes depend on DWARF and forbid wildcards.
- Study notes: split mental model into lexing, provider expansion, provider-specific parsing, then checker validation. The parser both normalizes and mutates raw user input, including replacing targets with resolved absolute paths.

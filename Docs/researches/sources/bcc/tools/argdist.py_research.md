# Research: sources/bcc/tools/argdist.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tools/argdist.py`
- Purpose: configurable tracing tool that builds BPF programs to histogram or frequency-count function arguments, return values, entry arguments, latency, tracepoint fields, and USDT args.
- Important symbols/configuration: `Probe` class parses specifiers like `p:c:write(int fd):int:fd`; supports aliases `$PID`, `$COMM`, `$retval`, `$entry(...)`, `$latency`; `Tool` aggregates probes and generates one BPF source blob.
- Dependencies: `bcc.BPF`, `USDT`, `StrcmpRewrite`, `argparse`, `re`, `traceback`.
- Integration role: one of the most dynamic tools in the tree; it is effectively a DSL compiler from CLI specifiers to BPF C plus attachment logic.
- Risks: string-templated codegen is complex and fragile. Entry/return probe coordination, string handling, and USDT arg typing are all easy breakpoints. Feature behavior depends on kernel batch-map support and available symbols.
- Study notes: the key design is two-phase rewriting: parse/alias substitution, then optional entry-probe generation when exit probes reference entry-time state.

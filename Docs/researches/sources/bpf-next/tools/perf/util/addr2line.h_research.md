# Research: sources/bpf-next/tools/perf/util/addr2line.h

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/addr2line.h`
Purpose: public declaration for the addr2line lookup helper.

Important symbols/configuration: `cmd__addr2line(...)`.

Dependencies/integration: used by symbol/source-line resolution code.

Risks: header assumes callers understand ownership of returned `file` strings and inline-node side effects.

Study notes: pair with implementation for protocol details.

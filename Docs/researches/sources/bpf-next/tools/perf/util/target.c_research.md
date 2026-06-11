# Research: sources/bpf-next/tools/perf/util/target.c

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/target.c`
- Purpose: validates target-selection options and resolves user identifiers.
- Important symbols/config: `target__validate()`, `parse_uid()`, `target__strerror()`, and the static `target__error_str[]` table.
- Dependencies: target struct/enum definitions from `target.h`, passwd/NSS APIs, string helpers, and generic errno formatting.
- Integration role: normalizes mutually exclusive command targets before recording/report setup and converts validation outcomes into user-facing messages.
- Risks: validation mutates the input target in place by clearing conflicting selections; it reports only the first override reason while potentially applying multiple mutations; UID lookup uses a fixed 1 KiB NSS buffer.
- Study notes: precedence is explicit: PID/TID overrides CPU and system-wide, BPF overrides CPU/PID/per-thread, and per-thread is disabled if system-wide or CPU targeting is requested.

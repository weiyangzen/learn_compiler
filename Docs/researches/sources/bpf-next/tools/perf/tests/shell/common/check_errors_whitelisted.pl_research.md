# Research: sources/bpf-next/tools/perf/tests/shell/common/check_errors_whitelisted.pl

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/common/check_errors_whitelisted.pl`
- Purpose: stderr validator against an allowlist.
- Important symbols/config: reads regexes from a whitelist file, then requires every stdin line to match one of them.
- Dependencies/integration: commonly used for perf stderr, where some warnings are tolerated but unrecognized errors are not.
- Risks/study notes: whitelist maintenance matters; stale regexes can turn harmless stderr changes into failures.

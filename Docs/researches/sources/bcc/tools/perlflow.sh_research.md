# Research: sources/bcc/tools/perlflow.sh

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/perlflow.sh`
Purpose: wrapper for Perl function-flow tracing via `lib/uflow.py -l perl`. Integration: shell indirection keeps one generic tracer backend with language-specific presets. Risk/study note: no validation or quoting beyond `"$@"`; behavior is delegated.

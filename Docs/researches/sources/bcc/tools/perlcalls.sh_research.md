# Research: sources/bcc/tools/perlcalls.sh

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/perlcalls.sh`
Purpose: thin language-specific wrapper invoking `lib/ucalls.py -l perl`. Integration: depends entirely on sibling `lib/ucalls.py` and passes through CLI arguments. Risk/study note: path resolution is relative to script location, so installation layout must preserve `tools/lib`.

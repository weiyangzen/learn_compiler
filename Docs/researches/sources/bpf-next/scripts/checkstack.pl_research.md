# Research: sources/bpf-next/scripts/checkstack.pl

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/checkstack.pl`
- Purpose: parses `objdump -d` text from stdin and reports functions whose inferred stack usage exceeds `min_stack` (default `512`), sorted by descending size.
- Important symbols/config: arch-specific regexes in `$re` and `$dre`; `$funcre` detects function labels; optional `$sub` hook handles special cases like ARM `push`; `@stack` collects formatted output lines.
- Dependencies/integration: depends on objdump output shape and architecture naming; meant for kernel images/modules (`vmlinux`, `.ko`) and uses `file format` lines to label module origin.
- Risks: all stack accounting is heuristic and regex-driven, so compiler output changes or unhandled prologue forms can undercount/overcount; dynamic stack adjustments are only partially modeled; unknown arch exits immediately.
- Study notes: `arm_push_handling()` counts register-list pushes when frame pointers are enabled; signed/hex fixups around large values are compensating for encoded negative immediates.

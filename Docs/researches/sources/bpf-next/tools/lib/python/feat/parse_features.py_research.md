# Research: sources/bpf-next/tools/lib/python/feat/parse_features.py

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/python/feat/parse_features.py`
Parses `Documentation/features/**/arch-support.txt` files into structured feature tables and emits several ReST/text report formats (per-arch, per-feature, matrix, terse list). Key configuration is the expected comment/table syntax and `status_map` sort order; risks are format fragility, global width bookkeeping affecting output layout, and only shallow validation beyond presence of required sections.

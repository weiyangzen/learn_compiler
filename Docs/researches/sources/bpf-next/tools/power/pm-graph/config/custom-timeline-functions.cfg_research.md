# Research: sources/bpf-next/tools/power/pm-graph/config/custom-timeline-functions.cfg

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/config/custom-timeline-functions.cfg`
Advanced pm-graph config showing how to override built-in timeline and dev-timeline probe lists. Important settings enable `dev` mode, disable default timeline function sets, and define x86_64-specific kprobe formatting entries for suspend/resume and device-centric functions. Integration role is as a user-supplied function-annotation layer for `sleepgraph.py`. Risks: entries are architecture/register-layout-specific, so misuse can silently produce bad labels or missing probe data.

# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_mcr.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_mcr.h`
Purpose: public MCR steering/access API and DSS-iteration helpers. Important symbols: init APIs, unicast/multicast accessors, steering-query helpers, dump helper, DSS conversion helpers, and `for_each_*dss` macros. Dependencies/integration: used by GT code, topology-sensitive register programming, and debugfs. Risks/study: macros hide steering conversion logic; callers still need correct forcewake discipline.

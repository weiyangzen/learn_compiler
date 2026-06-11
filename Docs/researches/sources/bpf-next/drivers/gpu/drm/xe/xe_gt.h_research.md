# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt.h`
Purpose: GT public interface and common iteration/helper macros. Important symbols/config: `for_each_hw_engine`, engine-instance mask helpers, reset helpers, lifecycle prototypes, `xe_gt_any_hw_engine*()`, and inline predicates for GT type, indirect ring state, USM engine, and recovery pending. Dependencies/integration: heavily included across Xe core. Risks/study: macros encode assumptions about `gt->hw_engines` layout and are widely performance-critical.

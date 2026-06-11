# Research: sources/bpf-next/include/linux/input/touch-overlay.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/touch-overlay.h`
Purpose: helper API for touch-overlay mapping/processing.  
Important symbols: map/setup, touchscreen abs extraction, mapping checks, per-contact processing, and frame sync functions operating on a `list_head`-managed overlay state.  
Dependencies/integration: integrates with `input_dev` and multitouch positions.  
Risks/study notes: API is opaque from this header alone; callers need implementation context to understand list ownership and mapping semantics.

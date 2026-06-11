# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ap.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ap.h`
Public declarations for AP/IBSS helpers, beacon command preparation, rate-flag derivation, and early key staging/freeing. It is a thin API header consumed by AP-facing control paths and debugfs beacon injection helpers.

Integration role is straightforward, but it also exposes which AP behaviors are split into reusable primitives (`set_tim_idx`, `send_beacon_template_cmd`). Low risk; the real semantics live in `ap.c`.

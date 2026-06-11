# Research: sources/bpf-next/include/dt-bindings/pinctrl/sppctl-sp7021.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/sppctl-sp7021.h`
Purpose: SP7021-specific Sunplus pinctrl function/group IDs. Important symbols: the large ordered `MUXF_*` single-pin function list and `GROP_*` grouped-function list. Dependencies: includes `sppctl.h`. Integration: DTS uses these IDs with the generic Sunplus packing macros from `sppctl.h` to describe pin muxing. Risks/study: comments explicitly say ordering must not change because it mirrors hardware register order and driver array order.

# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn351/dcn351_fpu.c

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn351/dcn351_fpu.c`
This is a close DCN3.51 fork of the DCN35 policy layer with newer hardcoded SOC states (`dcn3_51_soc`) and the same major responsibilities: update bounding boxes, populate DML pipes, and choose z-state support. The pipe-population logic and most clock-table handling are near-clones of DCN35, but z-state policy is stricter: comments say DCN351 does not support z9/z10, and `dcn351_decide_zstate_support()` only permits Z8 under limited eDP/PSR/replay conditions. Biggest risks are code drift from duplication and the suspicious `support = allow_z8 ? allow_z8 : DCN_ZSTATE_SUPPORT_DISALLOW;`, which relies on a boolean value matching a specific enum constant.

# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-pe.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-pe.h`
- Purpose: shared PE-side type definitions, link IDs, and helper APIs.
- Important symbols: `enum dc_link_id`, `enum dc_lb_mode`, `enum dc_pec_clken`, structs `dc_cf`, `dc_ed`, `dc_lb`, `dc_pe`, and init/routing prototypes.
- Dependencies: device/clock/regmap plus `dc-de.h`.
- Integration role: common routing vocabulary for how DC blocks select each other as inputs.
- Risks: numeric `dc_link_id` values are hardware encodings, so reordering/renumbering would break routing.
- Study notes: only two display fetch-unit slots are modeled: one FetchLayer and one FetchWarp.

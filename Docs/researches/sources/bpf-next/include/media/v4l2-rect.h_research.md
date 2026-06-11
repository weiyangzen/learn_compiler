# Research: sources/bpf-next/include/media/v4l2-rect.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-rect.h`
- Purpose/integration: small inline geometry helper library for `struct v4l2_rect`, used by crop/compose/selection code.
- Key symbols/deps: setters/clampers (`v4l2_rect_set_*`, `v4l2_rect_map_inside`), comparisons (`same_size`, `same_position`, `equal`), geometry ops (`intersect`, `scale`, `overlap`, `enclosed`). Depends only on `videodev2.h`.
- Risks/study notes: `v4l2_rect_scale()` zeroes output when source dimensions are zero and forces horizontal results to even values with `& ~1`, which is easy to miss if studying coordinate preservation. Intersection and overlap logic use inclusive/exclusive arithmetic on `left + width` / `top + height`, so edge-touching does not count as overlap.

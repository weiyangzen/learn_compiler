# Research: sources/bpf-next/drivers/video/of_display_timing.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/of_display_timing.c`
- Purpose: OF parser converting `display-timings` DT nodes into `struct display_timing` / `struct display_timings`.
- Important symbols/config: `parse_timing_property()` accepts either single-value or min/typ/max triples; `of_parse_display_timing()` fills timing entries plus polarity/interlace flags; exported `of_get_display_timing()` and `of_get_display_timings()`.
- Dependencies: OF property APIs, `display_timing` structures, and `display_timings_release()` from elsewhere.
- Integration role: shared DT parsing utility used by display/fb drivers that want panel or controller timings from device tree.
- Risks: parsing is strict and fails the whole timing on malformed properties; `ret |= ...` aggregates errors coarsely; native mode defaults to first child if `native-mode` phandle is absent.
- Study notes: sync clock polarity is inferred from pixel clock polarity if `syncclk-active` is missing; `of_get_display_timings()` allocates per-child `display_timing` objects and records the native index.

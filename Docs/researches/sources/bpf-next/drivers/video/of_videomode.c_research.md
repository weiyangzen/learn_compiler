# Research: sources/bpf-next/drivers/video/of_videomode.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/of_videomode.c`
- Purpose: thin helper converting DT `display-timings` into a single `struct videomode`.
- Important symbols/config: exported `of_get_videomode(np, vm, index)`; supports `OF_USE_NATIVE_MODE`.
- Dependencies: `of_get_display_timings()`, `videomode_from_timings()`, and `display_timings_release()`.
- Integration role: convenience API for drivers that only need one resolved mode rather than the full timing set.
- Risks: reparses and allocates the full timings list on each call; errors collapse to `-EINVAL` when no timings are found.
- Study notes: actual conversion logic lives in `videomode.c`; this file is mostly DT plumbing.

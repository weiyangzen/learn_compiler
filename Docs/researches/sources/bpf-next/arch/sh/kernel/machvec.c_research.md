# Research: sources/bpf-next/arch/sh/kernel/machvec.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/machvec.c`
- Purpose: machine-vector selection and defaulting; parses `sh_mv=` early param, searches the `.machvec.init` section, and fills missing callbacks with generic implementations in `sh_mv_setup()`.
- Integration: establishes `sh_mv`, which `setup.c`, IRQ init, memory init, and mode-pin queries all consume. Risk/study: invalid `sh_mv=` panics after printing available vectors; section alignment is explicitly sanity-checked.

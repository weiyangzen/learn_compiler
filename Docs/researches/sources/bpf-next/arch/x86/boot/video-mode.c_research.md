# Research: sources/bpf-next/arch/x86/boot/video-mode.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/video-mode.c`
Contains generic video-mode selection logic across all registered card backends: probing cards, testing if a mode is defined, matching menu IDs or resolutions to `mode_info`, optionally recalculating VGA vertical timings, and storing the selected canonical mode in `boot_params`. It is the dispatcher layer between the UI in `video.c` and per-backend setters.

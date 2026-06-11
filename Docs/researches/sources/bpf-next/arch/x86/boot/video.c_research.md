# Research: sources/bpf-next/arch/x86/boot/video.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/video.c`
Top-level video selection UI and state preservation layer: it stores current mode/cursor data, optionally displays a mode menu, probes safe and unsafe card backends, switches modes, stores EDID/mode params, and restores saved text screens when possible. It integrates most of the video subsystem and is one of the few interactive parts of setup, with risks around heap use for saved screens and BIOS-driven mode transitions.

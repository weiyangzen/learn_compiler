# Research: sources/bpf-next/arch/x86/boot/video.h

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/video.h`
Declares the boot video subsystem ABI: mode-number namespaces, `mode_info`/`card_info`, global adapter/render-state flags, indexed VGA register helpers, and the linker-collected `video_cards` section. It is the contract tying together the various backend files and the generic mode-selection logic.

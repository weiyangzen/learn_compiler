# Research: sources/bpf-next/arch/parisc/video/video-sti.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/video/video-sti.c`
Small helper exporting whether a device is the primary PA-RISC video device. `video_is_primary_device()` fetches the built-in STI ROM descriptor with `sti_get_rom(0)` and returns `true` either when no built-in graphics exists or when the queried `dev` matches `sti->dev`.

Dependencies are STI core APIs and the arch video header. Integration role: lets framebuffer drivers decide default/primary status on PA-RISC. Risk is low; behavior deliberately falls back permissively when firmware exposes no built-in STI device.

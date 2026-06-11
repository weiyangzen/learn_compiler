# Research: sources/bpf-next/arch/sparc/video/video-common.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/video/video-common.c`
Purpose: helper to decide whether a device is the primary video/console device on SPARC. Important symbol: `video_is_primary_device()`, which checks `console_set_on_cmdline` and compares `dev->of_node` with `of_console_device`. Dependencies/integration: OF device tree and console core. Risks/study notes: intentionally simple policy; explicit command-line console selection overrides OF-based primary detection.

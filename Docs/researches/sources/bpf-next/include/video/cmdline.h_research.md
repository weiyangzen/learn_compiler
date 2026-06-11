# Research: sources/bpf-next/include/video/cmdline.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/video/cmdline.h`
Purpose: video command-line option lookup API, with fbdev compatibility shim gated by `CONFIG_FB_CORE`. Integration is minimal and read-only; `__video_get_options()` is explicitly marked compatibility-only.

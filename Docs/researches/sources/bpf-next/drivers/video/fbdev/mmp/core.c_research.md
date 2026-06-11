# Research: sources/bpf-next/drivers/video/fbdev/mmp/core.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/core.c`
Common framework for Marvell MMP display objects: it manages global lists of registered panels and paths, path/panel matching by name, overlay lookup, default status/modelist helpers, and path object allocation/destruction. Important symbols are `mmp_register_panel`, `mmp_unregister_panel`, `mmp_get_path`, `mmp_register_path`, `mmp_unregister_path`, and the internal `disp_lock`; integration-wise, all MMP panel, controller, and fb pieces use this module as their rendezvous layer. Risks/study notes: matching is name-string based and first-hit wins, so registration order and unique path names matter.

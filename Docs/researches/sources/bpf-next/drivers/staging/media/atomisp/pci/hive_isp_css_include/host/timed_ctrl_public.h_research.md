# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/timed_ctrl_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/timed_ctrl_public.h`
Timed-control API for scheduling writes: direct register store plus generic, SP-targeted, and GPIO-targeted send-command helpers. It depends on multiple subsystem IDs from `system_local.h`. The visible risk is ABI permanence around misspelled `*_commnd` names, which are likely intentionally preserved.

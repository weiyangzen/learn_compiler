# Research: sources/bpf-next/include/linux/wireless.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/wireless.h`
Kernel-side wrapper over wireless extensions UAPI, only adding 32-bit compat event/point layouts under `CONFIG_COMPAT`. Important symbols are `compat_iw_point`, `__compat_iw_event`, and the various compat event-length macros used when marshaling ioctl/event data across compat syscalls. Integration is with legacy wireless-extensions handlers; the main ABI risk is structure sizing/alignment across native vs compat paths.

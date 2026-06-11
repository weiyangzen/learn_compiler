# Research: sources/bpf-next/include/linux/vt.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vt.h`
Small VT wrapper header around `uapi/linux/vt.h`, adding notifier event IDs and the `vt_kmsg_redirect()` API. The only config sensitivity is `CONFIG_VT_CONSOLE`, where the redirect helper is either real or a stub returning 0. Integration role is minimal but cross-subsystem: console/VT code can signal allocation, deallocation, write, update, and prewrite events.

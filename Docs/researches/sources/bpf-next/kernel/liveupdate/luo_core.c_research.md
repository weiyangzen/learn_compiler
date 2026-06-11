# Research: sources/bpf-next/kernel/liveupdate/luo_core.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/luo_core.c`
- Purpose/integration: LUO top-level orchestration. Handles boot-time enablement, incoming/outgoing LUO FDT setup, `/dev/liveupdate` misc device, and top-level ioctls for session create/retrieve.
- Key symbols/deps: global state `luo_global`, early param `liveupdate`, startup paths `luo_early_startup()` / `luo_fdt_setup()`, reboot hook `liveupdate_reboot()`, open exclusivity via `luo_device_state.in_use`, ioctl dispatch table `luo_ioctl_ops`. Depends heavily on KHO APIs plus `luo_session_*` and `luo_flb_*`.
- Risks/study notes: open of `/dev/liveupdate` is singleton and also triggers session deserialization, so failure there blocks the whole userspace control plane. Incoming-tree parse errors can panic later via `luo_restore_fail()` policy.

# Research: sources/bpf-next/kernel/entry/virt.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/entry/virt.c`
- Purpose: handles pending thread work before transferring execution into guest mode.
- Important symbols/config: `xfer_to_guest_mode_work()`, exported `xfer_to_guest_mode_handle_work()`, checks `XFER_TO_GUEST_MODE_WORK` against thread flags.
- Dependencies/integration: reuses scheduler, `resume_user_mode_work(NULL)`, and architecture hook `arch_xfer_to_guest_mode_handle_work()`, intended for virtualization entry loops such as KVM.
- Risks/study notes: unlike user exit, this path assumes interrupts/preemption are already enabled by the outer guest loop; pending signal/notify bits abort guest entry with `-EINTR`.

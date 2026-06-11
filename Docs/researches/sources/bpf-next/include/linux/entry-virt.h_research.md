# Research: sources/bpf-next/include/linux/entry-virt.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/entry-virt.h`
Pre-guest-entry work handling for virtualization paths. Under `CONFIG_VIRT_XFER_TO_GUEST_WORK` it defines the pending-work mask `XFER_TO_GUEST_MODE_WORK`, a default arch hook `arch_xfer_to_guest_mode_handle_work()`, declarations for the common handler, and IRQ-disabled helpers for prepare/pending checks. Dependencies are thread flags, tick/nohz user-enter prep, and general scheduler/seccomp/syscall infrastructure. Integration is the last-mile transition from host kernel context into guest mode. Risk is mostly state-discipline: helpers distinguish racy quick checks from IRQ-disabled authoritative checks, and missed work bits can leak pending signals/reschedule state into guest entry.

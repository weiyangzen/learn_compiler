# Research: sources/bpf-next/include/linux/reboot-mode.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/reboot-mode.h`
Purpose: registration interface for reboot-mode drivers that write a magic value to persistent hardware before reboot. `struct reboot_mode_driver` combines device ownership, list linkage, a `write()` op, and a reboot notifier.

Dependencies/integration: integrates with device model and reboot notifier chain; managed and unmanaged registration helpers are declared. Risk is mainly lifecycle ordering: driver code must ensure the `write()` callback and storage backing remain valid until unregister.

Study notes: this header is narrowly scoped; real policy about when reboot mode is written lives in the implementation.

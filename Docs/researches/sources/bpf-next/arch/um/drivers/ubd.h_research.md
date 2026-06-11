# Research: sources/bpf-next/arch/um/drivers/ubd.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/ubd.h`
Purpose: shared declarations for UML block-device helper thread IPC.

Important symbols/configuration: `start_io_thread`, `io_thread`, `kernel_fd`, polling helpers, and `UBD_REQ_BUFFER_SIZE`.

Dependencies/integration: split between `ubd_kern.c` and `ubd_user.c`.

Risks/study notes: this interface is ABI-like within UML because request pointers are exchanged over a pipe to a helper thread.

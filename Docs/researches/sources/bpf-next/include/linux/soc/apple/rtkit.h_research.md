# Research: sources/bpf-next/include/linux/soc/apple/rtkit.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/apple/rtkit.h`
- Purpose: client-facing IPC library API for Apple RTKit co-processors.
- Important symbols: `struct apple_rtkit_shmem`, callback table `struct apple_rtkit_ops`, opaque `struct apple_rtkit`, and lifecycle/state/message APIs such as `*_init`, `boot`, `quiesce`, `shutdown`, `start_ep`, `send_message`, `poll`.
- Dependencies/integration: depends on `device`, DMA/coherent memory, `mailbox_client`, and completion-based async message submission. Callbacks split early atomic handling from worker-thread handling, and optionally override shared-memory allocation/mapping.
- Risks/study notes: API has strict context rules documented in comments; misuse across atomic/process context boundaries is a major hazard. `apple_rtkit_send_message()`’s completion only signals FIFO submission, not end-to-end processing.

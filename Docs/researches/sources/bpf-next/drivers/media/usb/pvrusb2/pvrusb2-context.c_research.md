# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-context.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-context.c`
**Purpose:** Global context manager for pvrusb2 devices and channels, including deferred initialization, disconnect handling, stream ownership, and a central notification thread. **Key symbols/config:** global context lists and waitqueues, `pvr2_context_thread_func()`, `pvr2_context_create()`, `pvr2_context_disconnect()`, `pvr2_channel_*()` helpers, `stream_sync_key`. **Deps/integration:** depends on hardware/stream abstractions from `pvrusb2-hdw*` and `pvrusb2-io*`; DVB/V4L2 sides attach `pvr2_channel`s to a shared `pvr2_context`. **Risks:** custom linked-list bookkeeping and manual notify flags make lifecycle bugs easy; destruction is deferred until disconnect plus last-channel release. **Study notes:** this file explains how multiple frontends share one hardware instance and why initialization is done in a safe kthread context.

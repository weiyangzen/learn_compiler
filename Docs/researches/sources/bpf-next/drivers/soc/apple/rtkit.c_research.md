# Research: sources/bpf-next/drivers/soc/apple/rtkit.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/apple/rtkit.c`
- Purpose: Apple RTKit IPC library implementing protocol negotiation, endpoint discovery, power-state management, shared-buffer setup, syslog/crashlog handling, and app-endpoint message dispatch.
- Important symbols: management message type/bitfield definitions; lifecycle API `apple_rtkit_init/free/reinit/boot/shutdown/poweroff/idle/quiesce/wake`; transport API `apple_rtkit_send_message()`, `apple_rtkit_start_ep()`, `apple_rtkit_poll()`; RX path queues `struct apple_rtkit_rx_work` onto an ordered workqueue.
- Dependencies/config: mailbox transport, RTKit ops callbacks, DMA-coherent shared memory or caller-provided `shmem_setup`, completions for boot/power acks.
- Integration role: reusable mid-layer for Apple coprocessor drivers that speak RTKit over an Apple mailbox.
- Risks: many internal message sends ignore return values after logging intent; endpoint validity is mostly runtime-checked via the discovered bitmap; crash handling marks the instance unusable until `reinit()`.
- Study notes: boot completion is split across endpoint-map discovery and IOP/AP power-state acknowledgements; system endpoints are auto-started once the last endpoint bitmap arrives.

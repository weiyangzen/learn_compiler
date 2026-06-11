# Research: sources/bpf-next/sound/soc/intel/catpt/ipc.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/catpt/ipc.c`
Implements CATPT host<->DSP message transport, including mailbox setup after firmware-ready, serialized request sending, immediate vs delayed reply completion handling, notification parsing, and split hardirq/threaded-IRQ paths. Core symbols are `catpt_ipc_arm()`, `catpt_dsp_do_send_msg()`, `catpt_dsp_process_response()`, `catpt_dsp_irq_handler()`, and `catpt_dsp_irq_thread()`; risks are limited recovery (`TODO` after timeout/coredump), strict outbox-size assumptions for request/reply buffers, and mixed locking (`mutex` for API serialization, `spinlock` for in-flight mailbox state).

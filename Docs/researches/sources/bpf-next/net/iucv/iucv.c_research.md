# Research: sources/bpf-next/net/iucv/iucv.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/iucv/iucv.c`
Low-level S390 IUCV infrastructure. It exposes the `iucv_if` API, manages CP command invocations, interrupt buffers, path/message operations, handler registration, CPU hotplug integration, and interrupt dispatch.

Important symbols and configuration:
- `iucv_if` exports function pointers for path/message operations and handler registration.
- CP command interface is built around `union iucv_param`, command-specific packed structs, and `iucv_call_b2f0`.
- Runtime state includes `iucv_handler_list`, `iucv_path_table`, per-CPU `iucv_param*`/`iucv_irq_data*`, CPU masks for declared buffers and enabled IRQs, plus task/work queues for interrupt delivery.
- Core exported APIs: `iucv_register/unregister`, `iucv_path_*`, `iucv_message_*`, `__iucv_message_receive/send`.

Dependencies and integration role:
- Deeply tied to S390 VM facilities: external IRQ registration, `system_ctl_*`, CP hotplug callbacks, DMA-addressable memory, and EBCDIC conversion.
- Serves as the backend consumed by `af_iucv.c` and potentially other IUCV users via `struct iucv_handler`.

Risks and study notes:
- Concurrency model is unusual: fast-path tasklet delivery for most interrupts, workqueue delivery for path-pending interrupts, plus explicit serialization with `iucv_table_lock` and `iucv_active_cpu`.
- CPU hotplug and “one non-SMP-capable handler” logic affect which CPUs are allowed to receive IUCV interrupts.
- `iucv_cleanup_queue` exists specifically to avoid stale pathid reuse races after sever/connect operations.
- Message APIs support both direct buffers and buffer lists (`IUCV_IPBUFLST`), and some paths bypass local BH locking (`__iucv_*` variants).

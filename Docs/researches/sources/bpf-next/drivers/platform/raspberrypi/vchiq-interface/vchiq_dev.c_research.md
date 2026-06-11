# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_dev.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_dev.c`
- Purpose: Userspace character-device ABI implementation for `/dev/vchiq`, including ioctl dispatch, per-open instance management, compat handling, and message/bulk marshaling.
- Key symbols: `vchiq_ioctl()`, compat helpers for 32-bit userspace, `vchiq_open()/release()`, per-ioctl helpers such as `vchiq_ioc_create_service`, `vchiq_ioc_queue_message`, `vchiq_ioc_await_completion`, `vchiq_irq_queue_bulk_tx_rx`.
- Dependencies: miscdevice registration, public ioctl ABI in `vchiq_ioctl.h`, core exported functions, debugfs instance hooks.
- Integration role: maps userspace requests onto core VCHIQ services and completion queues; also owns cleanup when a process exits with active services/bulks.
- Risks: many errno remaps (`-EINVAL` to `-EIO`, `-EAGAIN` to `-EINTR`) are ABI-significant; completion/message queue handling is complex and sensitive to interruption; release path force-terminates services and manually drains queued completions/messages.
- Study notes: compat support duplicates several structs to preserve 32-bit ABI layout; `instance->use_close_delivered` changes close semantics based on library version negotiation.

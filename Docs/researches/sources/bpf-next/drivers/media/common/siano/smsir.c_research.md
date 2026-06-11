# Research: sources/bpf-next/drivers/media/common/siano/smsir.c

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/siano/smsir.c`
- RC-core integration for Siano IR: converts firmware IR sample buffers into `ir_raw_event`s, allocates/registers an `rc_dev`, and names/parents it from board/core device metadata.
- Important symbols are `sms_ir_event()`, `sms_ir_init()`, and `sms_ir_exit()`; risks are significant here because `sms_ir_exit()` unconditionally calls both `rc_unregister_device()` and `rc_free_device()` on `coredev->ir.dev`, which looks like a double-free pattern after successful registration, and core code calls it unconditionally even when IR was never initialized.

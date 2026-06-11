# Research: sources/bpf-next/drivers/media/common/siano/smsir.h

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/siano/smsir.h`
- Header for Siano IR support, defining `struct ir_t` embedded in `smscore_device_t` plus config-dependent IR entry points or no-op stubs when `CONFIG_SMS_SIANO_RC` is disabled.
- Integration is straightforward, but the conditional stubs mean most callers do not need `#ifdef`s; study `ir_t` fields (`dev`, `name`, `phys`, `timeout`, `controller`) because they are the state shared between `smscore` startup/teardown and raw IR event handling.

# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_ishtp.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_ishtp.c`
ISHTP transport for ChromeOS EC firmware running on Intel ISH. It wraps EC packet exchange inside ISHTP messages with a small channel header, serializes command/response matching via tokens and a waitqueue, schedules MKBP event work, and handles client reset/reinit. Important symbols are `ish_send()`, `process_recv()`, `cros_ec_pkt_xfer_ish()`, and the probe/reset/remove callbacks. Dependencies are the Intel ISHTP client API plus the generic EC core. Risks/study notes: like the I2C v3 path, it mutates `ec_dev->dout` and only restores it on the success path around `cros_ec_prepare_tx()`; the global `init_lock` serializes initialization/reset across all ISHTP EC instances, not per device.

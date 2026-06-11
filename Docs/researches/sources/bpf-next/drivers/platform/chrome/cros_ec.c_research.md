# Research: sources/bpf-next/drivers/platform/chrome/cros_ec.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec.c`
ChromeOS EC core/MFD layer: it allocates shared command buffers, registers the main EC and optional PD child platform devices, handles IRQ event draining, sends sleep/resume host commands, and exposes notifier chains for normal events and panic events. Important symbols are `cros_ec_device_alloc()`, `cros_ec_register()`, `cros_ec_irq_thread()`, `cros_ec_sleep_event()`, and the PM helpers. It depends on the transport-specific `cmd_xfer`/`pkt_xfer` hooks from bus drivers plus the protocol helpers from `cros_ec_proto`. Risks/study notes: the registration error path calls `platform_device_unregister()` on fields that may still hold `ERR_PTR()` or unset values; sleep/resume behavior branches on ACPI-vs-firmware suspend style and assumes host-command support can fail harmlessly.

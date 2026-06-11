# Research: sources/bpf-next/drivers/iio/iio_core_trigger.h

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/iio_core_trigger.h`
Purpose: internal header for IIO trigger-consumer registration and poll-function attachment. Important symbols: `iio_device_register_trigger_consumer()`, `iio_trigger_attach_poll_func()`, and corresponding unregister/detach helpers. Dependencies: `CONFIG_IIO_TRIGGER`; otherwise all helpers become no-op stubs. Integration role: this is the core-side abstraction underlying many triggered-buffer drivers in this subset. Risks/study notes: drivers using higher-level triggered-buffer helpers may silently degrade to stub behavior when trigger support is absent at build time.

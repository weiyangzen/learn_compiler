# Research: sources/bpf-next/include/linux/iio/trigger.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/trigger.h`
Purpose: core IIO trigger provider API.  
Important symbols: `struct iio_trigger_ops`, `struct iio_trigger`, reference helpers, registration/unregistration APIs, immutable trigger assignment, trigger polling helpers, allocation helpers, and self-trigger validation helpers.  
Dependencies/integration: enabled under `CONFIG_IIO_TRIGGER`; trigger objects bridge providers and consumer poll functions, including virtual sub-IRQs for multiple consumers.  
Risks/study notes: the per-trigger IRQ pool and `attached_own_device` flag are central to non-obvious behavior; disabled builds leave only forward declarations, so consumers need config-aware guards.

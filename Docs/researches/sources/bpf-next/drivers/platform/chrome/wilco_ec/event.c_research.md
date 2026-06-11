# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/event.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/event.c`
- Purpose: exposes Wilco EC ACPI-generated extended events to userspace via `/dev/wilco_eventN` with read/poll semantics and a fixed-size circular queue.
- Important symbols: `ec_event_queue` implements overwrite-on-full buffering; ACPI notify handler executes method `QSET` on event `0x90`, parses packed `struct ec_event` records, and enqueues copies; char-device ops enforce single opener via `atomic_t available`.
- Dependencies/config: ACPI notify handling, cdev/class/IDA, wait queues, userspace copy APIs.
- Integration role: userspace-consumable event ABI for diagnostics/telemetry not represented by normal ACPI objects.
- Risks: queue overflow drops oldest events silently after `kfree(old_event)`; `event_read()` requires buffer at least `EC_ACPI_MAX_EVENT_SIZE`; lifecycle is intricate because device memory survives until all opens close.
- Study notes: the remove path relies on `hangup_device()` and embedded-device refcounting; this is the most complex lifetime management in the Wilco subset.

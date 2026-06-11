# Research: sources/bpf-next/drivers/misc/ibmasm/event.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/event.c`
- Purpose: circular-buffer event capture and reader coordination for service-processor events delivered via interrupts.
- Important symbols/configuration: `ibmasm_receive_event()` copies event payload into the next slot and increments a serial number; `ibmasm_get_next_event()` blocks until a newer serial is available or cancelled; reader registration tracks each consumer independently with `next_serial_number`.
- Dependencies/integration: fed by `ibmasm_receive_message()` in interrupt context and surfaced to userspace via `ibmasmfs` event files.
- Risks/study notes: readers can lose events if they lag, by design; `ibmasm_get_next_event()` starts scanning from `next_index` rather than from oldest slot, so understanding wrap behavior is important when auditing missed-event semantics.

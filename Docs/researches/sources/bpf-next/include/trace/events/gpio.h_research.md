# Research: sources/bpf-next/include/trace/events/gpio.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/gpio.h`
- Purpose: minimal generic GPIO tracepoints for direction changes and value get/set operations.
- Important symbols/config: only `gpio_direction` and `gpio_value`; fields are small and human-readable (`gpio`, direction/get-set flag, result/value).
- Dependencies/integration: generic tracepoint-only dependency on GPIO core call sites; no device-name or controller context is included.
- Risks/study notes: intentionally sparse, so correlation across controllers depends on GPIO numbering stability; suitable for lightweight debugging but not topology reconstruction.

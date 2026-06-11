# Research: sources/bpf-next/include/dt-bindings/thermal/thermal.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/thermal/thermal.h`
Generic thermal binding helper defining `THERMAL_NO_LIMIT` as `~0`. It is used as a sentinel for “unbounded” cooling-device limits in DT or thermal framework code. Risk/study note: the macro is intentionally typeless and will rely on the consumer’s integer width.

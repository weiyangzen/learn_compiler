# Research: sources/bpf-next/include/uapi/misc/pvpanic.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/misc/pvpanic.h`
Purpose: very small ABI exposing pvpanic event bits. Important symbols are `PVPANIC_PANICKED`, `PVPANIC_CRASH_LOADED`, and `PVPANIC_SHUTDOWN`, defined with `_BITUL`. Depends on `linux/const.h`; integration role is guest-to-hypervisor panic/shutdown signalling. Risk/study note: pure bit definitions, typically consumed by MMIO/IO device implementations elsewhere.

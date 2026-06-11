# Research: sources/bpf-next/include/uapi/linux/signal.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/signal.h`
- Purpose: small wrapper exporting common signal-stack flags atop arch-specific signal headers.
- Important symbols/config: `SS_ONSTACK`, `SS_DISABLE`, `SS_AUTODISARM`, `SS_FLAG_BITS`.
- Dependencies/integration: pulls in `asm/signal.h` and `asm/siginfo.h`; used with alternate signal stack APIs.
- Risks: real signal ABI is arch-defined in the included asm headers; this file is only the common supplement.
- Study notes: `SS_AUTODISARM` is the modern subtlety worth remembering.

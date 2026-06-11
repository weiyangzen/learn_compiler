# Research: sources/bpf-next/arch/s390/include/asm/chsc.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/chsc.h`
Purpose/role: public interface for CHSC PNSO structures and CHSC event notification. Important items are `struct chsc_pnso_area`, NAID entry formats, `PNSO_OC_*` opcodes, and the AP-config notifier registration APIs.

Dependencies/integration: consumed by CCW/CIO callers that query network address visibility through channel-subsystem calls. Study note: the request/response area is page-aligned and packed, so field layout is part of the hardware protocol.

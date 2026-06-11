# Research: sources/bpf-next/arch/powerpc/include/asm/io_event_irq.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/io_event_irq.h`
- Purpose: definitions for pSeries I/O event interrupt payloads and notification dispatch.
- Important symbols: IOEI type/subtype/scope constants, `PSERIES_IOEI_RPC_MAX_LEN`, `struct pseries_io_event`, notifier head `pseries_ioei_notifier_list`.
- Dependencies/integration: consumers subscribe through the atomic notifier chain and parse event records from platform event logs.
- Risks/study notes: payload struct includes a fixed 216-byte RPC data area; event subtype/scope decoding is entirely constant-driven.

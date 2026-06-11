# Research: sources/bpf-next/arch/sparc/include/asm/ldc.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/ldc.h`
- Purpose: high-level Logical Domain Channel API for sun4v/LDOM communication.
- Key symbols/config: `ldom_*` control helpers, `struct ldc_channel_config`, mode/debug/state/event constants, channel lifecycle (`ldc_alloc/bind/connect/...`), I/O APIs, mapping permissions, `struct ldc_trans_cookie`, and shared-memory/copy helpers.
- Dependencies/integration: directly includes `asm/hypervisor.h`; this is the driver-facing layer above the raw HV LDC services.
- Risks/study notes: mode semantics differ sharply between `RAW` and handshake-based modes; the header explicitly tells drivers how to react to `LDC_EVENT_RESET`, which is a good clue for studying state-machine code.

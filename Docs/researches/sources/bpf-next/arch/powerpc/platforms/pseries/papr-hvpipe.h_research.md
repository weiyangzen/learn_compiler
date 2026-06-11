# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-hvpipe.h

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-hvpipe.h`
- Purpose: local constants/types shared by the HVPIPE implementation.
- Important symbols/config: `HVPIPE_HMC_ID_MASK`, `HVPIPE_MAX_WRITE_BUFFER_SIZE`, `RTAS_HVPIPE_CLOSED`, `enum hvpipe_migrate_action`, `struct hvpipe_source_info`, `struct hvpipe_event_buf`.
- Dependencies: wait queues, list heads, UAPI header’s protocol header/flags.
- Integration role: defines per-source bookkeeping and event payload interpretation used by `papr-hvpipe.c` and migration integration.
- Risks: protocol/event semantics are encoded as simple flags and IDs, so producer/consumer must stay aligned with firmware/UAPI expectations.
- Study notes: source IDs are partitioned by high-byte type (`0x02` for HMC); event buffer only carries a source ID and one-byte event type.

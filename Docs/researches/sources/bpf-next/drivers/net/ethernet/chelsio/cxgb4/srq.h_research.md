# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/srq.h

Source group: `group-002436-3410837b6fdc`
Grouped report: `Docs/researches/groups/group-002436-3410837b6fdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/srq.h`
- Purpose: declares SRQ data structures and reply API for the T6 SRQ helper.
- Important symbols/configuration: `SRQ_WAIT_TO` defines a 5-second wait budget; `struct srq_entry` captures decoded table state (`valid`, `idx`, `qlen`, `pdid`, `cur_msn`, `max_msn`, `qbase`); `struct srq_data` holds overall size, current destination pointer `entryp`, completion, and a mutex.
- Dependencies/integration: pairs with `srq.c`; forward-declares `struct adapter` and `struct cpl_srq_table_rpl`.
- Risks: `idx` and `qlen` are `u8`, so any wider firmware values would truncate; the API shape suggests a single in-flight read buffer (`entryp`) unless external serialization uses `lock`.
- Study notes: this header is small but important for understanding that SRQ reads are serialized through shared mutable state rather than returned directly from the reply handler.

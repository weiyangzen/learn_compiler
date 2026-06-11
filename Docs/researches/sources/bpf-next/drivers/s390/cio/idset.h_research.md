# Research: sources/bpf-next/drivers/s390/cio/idset.h

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/idset.h`
- Purpose: public declaration surface for the `idset` helper.
- Important symbols: opaque `struct idset` plus the subchannel-oriented API.
- Dependencies: only `struct subchannel_id`.
- Integration role: hides bitmap layout while exposing set operations to other CIO code.
- Risks: no generic iterator or bounds-checked API is exposed here; callers depend on constructor-selected dimensions.
- Study notes: this header intentionally keeps the implementation opaque.

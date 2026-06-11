# Research: sources/bpf-next/fs/isofs/rock.h

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/rock.h`
Purpose: packed structure definitions and flag constants for SUSP/Rock Ridge records, plus Linux-specific `ZF` compression metadata. Important symbols: `struct rock_ridge` union members (`SP`, `CE`, `ER`, `RR`, `PX`, `PN`, `SL`, `NM`, `CL`, `PL`, `TF`, `ZF`) and flags like `RR_PX`, `RR_SL`, `TF_LONG_FORM`. Dependencies/integration: binary layout contract consumed directly by `rock.c`; packing and flexible arrays are ABI-relevant. Risks/study notes: parsing correctness depends on exact lengths and offset math because records are read from on-disk byte streams.

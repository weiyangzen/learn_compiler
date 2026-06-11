# Research: sources/bpf-next/drivers/s390/cio/ioasm.h

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/ioasm.h`
- Purpose: prototypes for low-level channel instruction wrappers and trace inclusion.
- Important symbols: declarations for `stsch`, `msch`, `tsch`, `ssch`, `csch`, `tpi`, `chsc`, `rsch`, `hsch`, `xsch`, `stcrw`.
- Dependencies: CIO/ORB types, CHPID/SCHID/CRW ABI, and `trace.h`.
- Integration role: common include for all higher layers issuing raw channel instructions.
- Risks: because the interface is very low-level, callers must interpret transformed condition codes and negative errors correctly.
- Study notes: pairing this header with `trace.h` shows the intended observability surface.

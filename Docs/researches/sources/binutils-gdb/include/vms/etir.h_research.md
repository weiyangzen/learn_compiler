# Research: sources/binutils-gdb/include/vms/etir.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/etir.h`
- Purpose: defines the opcode space for Extended Text Information and Relocation records.
- Important symbols: large constant families for stack (`ETIR__C_STA_*`), store (`STO_*`), operate (`OPR_*`), control (`CTL_*`), and store-conditional (`STC_*`) commands; `ETIR__C_HEADER_SIZE` fixes command header size.
- Data model: `struct vms_etir` is the ETIR record prefix with `rectyp` and `size`.
- Integration role: `EOBJ__C_ETIR` in `eobjrec.h` routes object text/relocation records to this command stream; assemblers/linkers interpret the embedded mini-IR.
- Risks/study notes: this is an interpreter-style ABI surface; correctness depends on exact opcode numbers and stack semantics, which are only named here, not structurally encoded.

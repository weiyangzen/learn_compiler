# Research: sources/binutils-gdb/include/vms/eicp.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eicp.h`
- Purpose: defines the external format for an Extended Image section Change Protection entry.
- Important symbols: `struct vms_eicp` has `baseva[8]`, `size[4]`, and `newprt[4]`.
- Integration role: referenced conceptually by `eiaf.h` through `chgprtoff`; this is one of the fixup/control payload types in image activation data.
- Dependencies: protection values are likely interpreted via `prt.h`, though this header does not include it.
- Risks/study notes: `newprt` is just a raw 32-bit field here; permission semantics live elsewhere, so decoding code must map it explicitly.

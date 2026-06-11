# Research: sources/binutils-gdb/include/vms/eiha.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eiha.h`
- Purpose: defines the Extended Image Activation subrecord containing transfer addresses and optional shared-image initialization entry.
- Important symbols: `struct vms_eiha` stores a `size`, four transfer-address pairs split into low/high 32-bit words, and optional `inishr` address fields.
- Integration role: `eihd.h` points to activation data via `activoff`; this header describes one such payload.
- Dependencies: the `EIHD__M_INISHR` flag in `eihd.h` controls whether `inishr` is meaningful.
- Risks/study notes: 64-bit addresses are represented as paired 32-bit fields rather than a single 8-byte array, so code must reconstruct them consistently.

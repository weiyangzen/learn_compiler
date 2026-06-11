# Research: sources/binutils-gdb/include/vms/lbr.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/lbr.h`
- Purpose: comprehensive external-format definitions for Alpha/IA-64/VAX VMS libraries and their indexes.
- Important symbols: library type constants `LBR__C_TYP_*`, version/sanity constants (`LHD_SANEID*`, `LBR_MAJORID`, `LBR_ELFMAJORID`), and many record structs: `vms_lhd`, `vms_idd`, `vms_indexdef`, `vms_rfa`, `vms_idx`, `vms_elfidx`, `vms_lhs`, `vms_lns`, `vms_datadef`, `vms_kbn`, `vms_mhd`, `vms_luh`, `vms_luhdef`, `vms_leh`.
- Integration role: this header is the ABI map for library archive readers/writers, including classic and ELF-era index formats.
- Dependencies: internal cross-struct dependencies are dense, especially `vms_rfa` as the common location reference and ELF index flags like `ELFIDX__LISTRFA` that redirect to list-head/list-node records.
- Risks/study notes: many records use variable-length trailing data or chained RFAs; parsers need careful bounds checks, recursion/chain limits, and version-specific decoding.

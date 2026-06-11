# Research: sources/binutils-gdb/bfd/ecofflink.c

Source group: `group-000096-b858d8fd6761`
Grouped report: `Docs/researches/groups/group-000096-b858d8fd6761_research.md`

## `sources/binutils-gdb/bfd/ecofflink.c`
- Purpose: ECOFF debug-info linker support, including debug accumulation across input files, external-symbol debug emission, nearest-line lookup, and common helpers for auxiliary-type swapping and small common data.
- Important symbols/configuration: `_bfd_ecoff_scom_section` defines ECOFF small common storage; `_bfd_ecoff_swap_tir_*` and `_bfd_ecoff_swap_rndx_*` decode/encode packed aux records; `struct accumulate` plus `struct shuffle` model deferred debug-data assembly; `bfd_ecoff_debug_init`, `bfd_ecoff_debug_accumulate`, `bfd_ecoff_debug_accumulate_other`, and `bfd_ecoff_write_accumulated_debug` are the core link-time pipeline; `bfd_ecoff_debug_externals` and `bfd_ecoff_debug_one_external` build external debug symbol/string tables; `_bfd_ecoff_locate_line` and `lookup_line` implement address-to-file/function/line resolution.
- Dependencies: uses BFD hash tables, `objalloc`, ECOFF `HDRR/FDR/PDR/SYMR/EXTR/RFDT`, backend swap vtables, and stab constants (`STABS_SYMBOL`) to distinguish ECOFF-native vs stabs debugging.
- Integration role: `ecoff.c` calls into this file to free debug info, accumulate/link debug data during final link, emit external debug tables during object writes, and answer `find_nearest_line`; the accumulated-buffer accessors also support MIPS ELF paths noted in comments.
- Risks: the FDR merge heuristic uses filename plus symbol/aux counts, which can alias distinct headers; final-link string dedup changes semantics versus relocatable mode; `lookup_line` contains an explicit “Horrible Hack” scanning all FDRs because some producer outputs violate expected FDR/PDR ordering; bufferization of some debug outputs undermines the otherwise streaming-oriented shuffle design.
- Study notes: the shuffle lists are the key memory-saving abstraction; `ifdmap`/RFD remapping is what keeps external symbol FDR references valid after debug merging; line decoding handles packed deltas and DEC profile-entry gaps (`pdr.prof`); non-ECOFF inputs get a synthetic FDR and local symbols only.

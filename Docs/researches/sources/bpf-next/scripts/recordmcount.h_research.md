# Research: sources/bpf-next/scripts/recordmcount.h

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/recordmcount.h`
Macro template included twice by `recordmcount.c` to generate 32-bit and 64-bit implementations for scanning relocation sections and appending `__mcount_loc`. Key logic includes `find_secsym_ndx`, `sift_rel_mcount`, `nop_mcount`, `append_func`, and `do_func`; it is the algorithmic core of mcount recording, with subtle risks around special section numbering, MIPS fake mcount filtering, and relocation/addend correctness.

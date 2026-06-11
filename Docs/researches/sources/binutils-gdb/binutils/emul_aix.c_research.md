# Research: sources/binutils-gdb/binutils/emul_aix.c

Source group: `group-000158-50a33aec1af6`
Grouped report: `Docs/researches/groups/group-000158-50a33aec1af6_research.md`

## `sources/binutils-gdb/binutils/emul_aix.c`
- Purpose: AIX-specific `ar` emulation layer controlling archive format defaults and 32/64-bit object acceptance.
- Important symbols/config: mutable policy flags `big_archive`, `X32`, `X64`; `check_aix` filters objects by BFD target vector; `ar_emul_aix_parse_arg` recognizes `-g`, `-X32`, `-X64`, `-X32_64`; exported `bin_aix_emulation`.
- Dependencies: `binemul.h`, `bfdlink.h`, COFF/XCOFF headers, `do_ar_emul_append`, `AR_EMUL_*` macros, and external BFD target vectors `rs6000_xcoff_vec`, `rs6000_xcoff64_vec`, `rs6000_xcoff64_aix_vec`.
- Integration role: plugs into the generic binutils emulation transfer table so archive operations can enforce AIX archive/member rules.
- Risks: `big_archive` is written but not read in this file, so behavior depends on external consumers; object filtering only checks known XCOFF vectors.
- Study notes: append path delegates to generic helper with `check_aix` callback, while replace path performs the list insertion directly after the same validation.

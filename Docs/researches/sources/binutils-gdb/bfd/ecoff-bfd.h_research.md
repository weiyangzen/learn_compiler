# Research: sources/binutils-gdb/bfd/ecoff-bfd.h

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/ecoff-bfd.h`
- Purpose: public ECOFF/BFD interface declarations for GP setup and ECOFF debug accumulation/writing.
- Important symbols/deps: exports `_bfd_ecoff_scom_section` plus APIs like `bfd_ecoff_set_gp_value`, `bfd_ecoff_set_regmasks`, `bfd_ecoff_debug_init/free/accumulate`, `bfd_ecoff_debug_externals`, `bfd_ecoff_debug_size`, and debug writers.
- Integration/risk/study: this is ABI-facing glue between BFD back ends and ECOFF debug/link flows; signature changes here ripple across all ECOFF users, especially the accumulate/write pipeline driven by `ecoff_debug_info`, `ecoff_debug_swap`, and `bfd_link_info`.

# Research: sources/binutils-gdb/gprofng/src/comp_com.c

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/comp_com.c`
This file implements metadata tables and type logic for compiler-commentary messages, especially mapping `COMPMSG_ID` values to format classes, primitive/high-level parameter kinds, visibility bits, and localized display strings. Key mechanisms are `ccm_vis_index()` for sparse ID-to-table indexing, `ccm_num_params()`, `ccm_paramlist_index()`, `ccm_param_primtype()`, `ccm_param_hightype()`, and `ccm_vis_init()`, which populates a large `ccm_attrs` table using `catgets`. Dependencies are `comp_com.h`, `libiberty` allocation helpers, locale/catalog APIs, and `assert`; integration-wise this is the decoder/formatter backbone for `.compcom` consumer tools. Risks are maintenance-heavy manual synchronization: adding a new message requires touching multiple switch statements plus the initialization table, and the code relies on `assert(0)` for impossible cases rather than recoverable validation.

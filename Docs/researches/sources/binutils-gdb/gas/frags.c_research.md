# Research: sources/binutils-gdb/gas/frags.c

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/frags.c`
Purpose: core frag allocator/manager for GAS variable-length output pieces, including growth, chaining, relaxation metadata, alignment, and fixed-offset reasoning.

Important symbols/configuration: `totalfrags`, `frag_init`, `frag_alloc`, `frag_grow`, `frag_new`, `frag_more`, `frag_var`, `frag_variant`, `frag_wane`, `frag_align`, `frag_align_pattern`, `frag_align_code`, `frag_now_fix[_octets]`, `frag_offset_fixed_p`, `frag_offset_ignore_align_p`, `frag_gtoffset_p`. `frag_alloc_check` rejects allocations in absolute/common sections.

Dependencies/integration: depends on `as.h`, `subsegs.h`, `obstack.h`, globals like `frchain_now`, `frag_now`, `now_seg`, `absolute_section`, `text_section`, `mri_common_symbol`, listing state, and target hooks such as `TC_FRAG_INIT`. This is central to assembly emission and later relaxation.

Risks: correctness depends on exact obstack behavior and `fr_fix/fr_var/fr_offset` invariants; overflow checks exist but large-frag behavior remains delicate. `frag_offset_*` functions are conservative and encode assumptions about `rs_fill`/alignment frags only.

Study notes: `frag_new` finalizes the previous frag’s fixed size by subtracting caller-supplied variable tail capacity; `frag_var` reserves max tail bytes first, then converts the old frag into a relaxable record.

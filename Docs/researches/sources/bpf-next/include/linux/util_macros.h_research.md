# Research: sources/bpf-next/include/linux/util_macros.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/util_macros.h`
Purpose: small generic helper macros used across the kernel. Important symbols: `for_each_if`, `find_closest`, `find_closest_descending`, `PTR_IF`, `u64_to_user_ptr`, `is_insidevar`. Dependencies: compiler/typecheck/math/stddef helpers. Integration role: utility layer for iteration hygiene, array nearest-neighbor lookup, dead-code-friendly conditional pointer assignment, and user pointer casting. Risks: `find_closest*` assume sorted arrays and use `long` intermediates; signedness caveat is documented; `PTR_IF` requires `ptr` really be a pointer expression. Study notes: `u64_to_user_ptr` adds typechecking and is safer than ad hoc casts in ioctl handlers.

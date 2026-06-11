# Research: sources/bpf-next/include/linux/swab.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/swab.h`
- Purpose: kernel-facing byte-swap convenience header that aliases UAPI swap primitives and adds array helpers.
- Important symbols/config: macro aliases expose `swab16/32/64`, pointer, and in-place forms; helpers `swab16_array()`, `swab32_array()`, `swab64_array()` loop over arrays and call the in-place primitive.
- Dependencies/integration: built directly on `<uapi/linux/swab.h>`; used anywhere kernel code wants bulk endian conversion without open-coding loops.
- Risks/study notes: array helpers mutate in place and take element counts, not byte counts. They are simple wrappers, so performance and constant-folding properties come from the underlying UAPI/compiler implementations.

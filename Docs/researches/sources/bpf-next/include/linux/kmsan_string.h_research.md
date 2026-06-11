# Research: sources/bpf-next/include/linux/kmsan_string.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kmsan_string.h`
- Purpose: central declaration point for KMSAN-provided string/memory primitive overrides.
- Important symbols/config: prototypes for `__msan_memcpy`, `__msan_memset`, and `__msan_memmove`.
- Integration role: other headers can refer to these symbols without open-coding declarations, supporting KMSAN’s replacement of default memory routines.
- Risks/study notes: no config gating here, so include users assume the symbols exist in KMSAN builds/override contexts.

# Research: sources/bpf-next/arch/xtensa/kernel/align.S

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/align.S`
Purpose: fast handlers for unaligned/load-store exceptions. Key symbols: `fast_load_store`, `fast_unaligned`, `fast_unaligned_fixup`, endian-dependent extraction/shifting macros, instruction decode constants. Dependencies: optional MMU/user access, register-frame offsets, exception table fixup slots. Integration role: emulates select misaligned loads/stores in exception context and falls back to normal handlers when unsupported. Risks/study notes: dense instruction decoding, double-exception recovery, and special user-MMU paths make this a high-risk assembly file.

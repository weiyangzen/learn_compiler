# Research: sources/bpf-next/arch/arm64/kernel/compat_alignment.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/compat_alignment.c`
Purpose: fixes up 32-bit user misaligned access traps by decoding ARM/Thumb instructions and emulating affected LDRD/STRD/LDM/STM forms.

Important symbols/configuration: instruction-field macros, `do_alignment_ldrdstrd()`, `do_alignment_ldmstm()`, Thumb-to-ARM conversion helpers, `do_alignment_t32_to_handler()`, and top-level `do_compat_alignment_fixup()`.

Dependencies/integration: uses compat mode checks, `get_user`/`put_user`, perf alignment-fault events, and `arm64_skip_faulting_instruction()`.

Risks/study notes: only multiword instructions that still fault on modern cores are handled; ordinary word-sized unaligned accesses are intentionally ignored. Thumb decoding is selective and returns `BAD_INSTR` for unsupported forms, pushing them back to normal fault handling.

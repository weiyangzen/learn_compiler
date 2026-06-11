# Research: sources/elfutils/backends/x86_64_corenote.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/x86_64_corenote.c`
- Purpose: Template implementation for x86-64 and x32 Linux core-note decoding.
- Key symbols: `prstatus_regs` maps general and segment/control registers from `NT_PRSTATUS`; `fpregset_regs` maps x87/MMX/SSE state from FP notes; width/type macros vary for `BITS == 64` vs x32; `PRSTATUS_REGSET_ITEMS` exposes `orig_rax`; `EXTRA_NOTES_IOPERM` pulls in x86-only extra note support before including `x86_corenote.c` and `linux-core-note.c`.
- Dependencies/integration/risks: Heavily coupled to Linux `user_regs_struct`/note layout and elfutils core-note templates. Integration role is core dump register extraction for both x86-64 and x32. Risk lies in mixed-width modeling: x32 uses 32-bit userspace ABI atop 64-bit kernel register payload assumptions in this shared template.

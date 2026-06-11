# Research: sources/binutils-gdb/gdb/alpha-tdep.h

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/alpha-tdep.h`
- Purpose: Alpha architecture public tdep header exposing register numbering, ABI constants, `alpha_gdbarch_tdep`, and helper prototypes.
- Important symbols/configuration: register constants (`ALPHA_*_REGNUM`), `ALPHA_NUM_REGS`, `ALPHA_REGISTER_SIZE`, `ALPHA_INSN_SIZE`, `ALPHA_NUM_ARG_REGS`; `alpha_gdbarch_tdep` fields for sigtramp hooks, sigcontext offsets, return-in-memory policy, and longjmp layout.
- Dependencies: includes `gdbarch.h`; forward-declares `regcache`; interfaces are implemented in `alpha-tdep.c` and consumed by OSABI/native files.
- Integration role: shared contract for Alpha Linux/BSD/native code; especially important are `dynamic_sigtramp_offset`, `sigcontext_addr`, and `pc_in_sigtramp`, which OSABI files populate.
- Risks: some fields are callback pointers with nullable defaults; callers must guard them, which the unwinder code does. Regnum values are ABI-stable and compatibility-sensitive.
- Study notes: the comments explain why some seemingly odd register slots remain reserved: remote protocol compatibility.

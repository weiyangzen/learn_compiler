# Research: sources/binutils-gdb/gdb/ppc-tdep.h

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-tdep.h`
- Purpose: primary shared PPC target-definition header for GDB.
- Important symbols/config:
  - Declares the main ABI entry points from `ppc-sysv-tdep.c`.
  - Defines `ppc_reg_offsets` and all generic regset supply/collect helpers.
  - Defines `ppc_gdbarch_tdep`, which carries PPC wordsize, ABI modes, register numbers, optional feature presence, simulator mappings, built-in vector types, and syscall-record hook.
  - Enumerates core register numbers including Altivec/VSX/SPE/PPR/DSCR/TAR/EBB/PMU/HTM/checkpointed registers.
  - Defines `ppc_insn_pattern` and instruction-pattern helpers used for trampoline matching.
  - Defines `ppc_inferior_data` with optional displaced-step buffers.
- Dependencies: `gdbarch.h`, target descriptions, and many consumers across PPC OSABI/native files.
- Integration role: this is the central contract that lets generic PPC logic and OS-specific backends share register numbering, feature flags, and ABI hooks.
- Risks:
  - Heavy reliance on `-1` sentinel register numbers; all callers must check presence correctly.
  - Fixed numeric register allocation means Linux-specific extensions and HTM pseudo-registers must stay globally consistent.
  - `ppc_gdbarch_tdep` is large and stateful; feature interactions are spread across many source files.
- Study notes: this header is the map for the whole PPC port. Read it before following any OS-specific file.

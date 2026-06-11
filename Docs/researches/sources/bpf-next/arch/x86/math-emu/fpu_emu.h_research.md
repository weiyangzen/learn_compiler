# Research: sources/bpf-next/arch/x86/math-emu/fpu_emu.h

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/fpu_emu.h`
- Purpose: Core emulator definitions: value/tag encodings, register access macros, state conventions, and major function prototypes.
- Important symbols: exponent/tag constants, `REV/DEST_RM/LOADED`, `FPU_Exception`, `FPU_REG`, `st(x)` access, sign/exponent/significand macros, and assembler routine declarations.
- Dependencies/integration: Pulls in `fpu_system.h`, kernel/user ABI headers, and generated `fpu_proto.h`.
- Risks/study notes: Many operations depend on raw type-punning through pointers; this header defines the subsystem’s internal data model. `PECULIAR_486` is a pervasive behavior knob.

# Research: sources/bpf-next/arch/mips/math-emu/cp1emu.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/cp1emu.c`
Purpose: full MIPS COP1/FPU instruction emulator, including branch-delay behavior, microMIPS translation, register-format handling, memory ops, arithmetic/conversion ops, COP1X, and exception signaling. Important symbols include `microMIPS32_to_MIPS32()`, `isBranchInstr()`, `cop1Emulate()`, `fpu_emu()`, `fpux_emu()`, and `fpu_emulator_cop1Handler()`, with heavy dependence on `ieee754*` helpers, FPU thread state, and instruction decode unions. This is a core ABI component for no-FPU and assistive-FPU execution; main risks are extreme complexity, architecture-version conditionals, and subtle delay-slot/ISA-mode correctness.

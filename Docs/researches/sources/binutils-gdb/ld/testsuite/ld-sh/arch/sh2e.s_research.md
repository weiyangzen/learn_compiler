# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh2e.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh2e.s`
- Purpose: generated acceptance corpus for `sh2e`, focused on the first floating-point-capable SH2-family variant.
- Important symbols/configuration: label `sh2e:`, `.section .text`, generator provenance in the header, and opcode/arch metadata kept in comments with `arch_sh2e_up`.
- Visible instruction coverage: the introduced block is almost entirely FPU state movement and scalar single-precision FP arithmetic: `FPUL`/`FPSCR` loads and stores, `fabs`, `fadd`, `fcmp/*`, `fdiv`, `fldi0/1`, `flds`, `float`, `fmac`, `fmov`, `fmul`, `fneg`, `fsts`, `fsub`, `ftrc`. Inherited content is the plain SH/SH2 integer/control baseline.
- Dependencies/integration role: this fixture defines the expected boundary between SH2 and SH2E in the test suite; later supersets such as `sh3e` and `sh4` inherit from this capability set.
- Risks/study notes: there is no double-precision/vector coverage here, so failures usually point to scalar FPU gating, `FPUL`/`FPSCR` register-class handling, or mnemonic aliasing between `fmov` and `fmov.s`.

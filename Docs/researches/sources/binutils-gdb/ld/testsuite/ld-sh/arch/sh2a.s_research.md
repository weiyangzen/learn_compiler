# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh2a.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh2a.s`
- Purpose: generated exhaustive assembler corpus for `sh2a`, meant to contain every instruction valid for this architecture and no extras; the local label `sh2a:` anchors the `.text` section for test assembly.
- Important symbols/configuration: the header records the generator (`gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl`) and source table (`opcodes/sh-opc.h`). Inline comments preserve the opcode template and architecture guards such as `arch_sh2a_up`, `arch_sh2a_nofpu_up`, and `arch_op32`. `.align 2` appears before PC-relative long/immediate forms.
- Visible instruction coverage: this file is much broader than earlier SH variants. It adds SH2A-specific 32-bit encodings (`mov.[bwl]`/`fmov.[sd]` with 12-bit displacement, `movi20`, `movi20s`), bit operations (`bclr`, `bset`, `bld`, `bst`, `band*`, `bor*`, `bxor*`), control/banked-register ops (`TBR`, `ldbank`, `stbank`, `resbank`), compact call/return variants (`jsr/n`, `rts/n`, `rtv/n`), saturating/clipping ops, and it also inherits full SH2E/SH4-adjacent floating-point coverage including double-register forms.
- Dependencies/integration role: this is a test fixture, not implementation logic. It depends entirely on the opcode metadata embedded in the generator comments and is intended to fail when the accepted SH2A instruction set in GAS/binutils changes.
- Risks/study notes: manual edits are explicitly invalid and will be overwritten. The file is brittle around alias-heavy instructions and mixed 16/32-bit encodings. The repeated `movml.l` display next to `movmu.l` comments is worth noticing during failures because it makes mnemonic-vs-encoding mismatches harder to spot.

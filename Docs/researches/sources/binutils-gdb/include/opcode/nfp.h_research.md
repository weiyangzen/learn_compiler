# Research: sources/binutils-gdb/include/opcode/nfp.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/nfp.h`
- Classifier header for Netronome Flow Processor instruction words, focused on ME 2.7 and 2.8 instruction-format detection.
- Important symbols: paired `NFP_ME27_*` and `NFP_ME28_*` mask/value macros for CMD, ALU_SHF, ALU, IMMED, LD_FIELD, CTX_ARB, LOCAL_CSR, BRANCH, BR_BYTE, BR_BIT, BR_ALU, and MULT; `nfp_cmd_mnemonic`.
- Dependencies: `bfd.h`, `<stdint.h>`, and `"elf/nfp.h"`; the 64-bit instruction representation is central.
- Integration role: fast instruction-family classification before deeper decode, and a mnemonic record type likely used by command-preprocessor parsing or pseudo-op mapping.
- Risks: ME27 and ME28 differ only in some masks, so copy/paste maintenance risk is high; the macros assume `instr` is already a 64-bit value; the file is classification-heavy but not a full operand schema, so downstream code must add substantial interpretation.
- Study notes: compare the paired mask/value sets to see architectural drift between ME27 and ME28; that is the main information encoded here.

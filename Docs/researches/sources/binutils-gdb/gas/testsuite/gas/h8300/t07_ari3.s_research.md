# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t07_ari3.s

Source group: `group-000225-832078e9c651`
Grouped report: `Docs/researches/groups/group-000225-832078e9c651_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t07_ari3.s`
- Purpose: encoding coverage for unary arithmetic/data-shaping instructions: `neg`, `tas`, zero/sign extension (`extu`, `exts`), including register and memory destinations where supported.
- Important symbols/configuration: `.h8300sx` again gates ISA features. The file systematically covers `neg.b/.w/.l`, `extu.w/.l`, `exts.w/.l`, and the immediate-count form `extu.l #2` / `exts.l #2`, plus a single `tas @er1`. Addressing modes span register, indirect, displacement, indexed, absolute, and auto-inc/dec for the unary memory-capable instructions.
- Dependencies: depends on GAS’s unary-op encoder paths, especially for extension instructions that have both register-only and memory-target forms in this syntax. `tas` is a singleton instruction with a very specific encoding and is likely handled specially.
- Integration role: regression file for operations that mutate one operand in place, which usually take different parser and encoder paths from binary ALU instructions.
- Risks: some forms here are unusual enough that they may be assembler-specific or ISA-variant-specific; changes to syntax validation could invalidate rows silently if test coverage elsewhere is weak. Since `tas` appears only once, any broader addressing restrictions for it are not explored here.
- Study notes: the file shows a strong structural split: `neg` first, then `tas`, then extension families. Watching how the opcode prefixes change between `.w` and `.l` forms is useful for understanding when H8 uses base opcodes versus longer prefixed encodings for unary instructions.

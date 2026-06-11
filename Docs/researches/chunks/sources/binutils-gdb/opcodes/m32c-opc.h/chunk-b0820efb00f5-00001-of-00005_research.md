## `sources/binutils-gdb/opcodes/m32c-opc.h`

This is a machine-generated CGEN opcode header for the M32C target in binutils/GDB. In the visible chunk, its main role is to establish frontend configuration for CGEN-based assemble/disassemble support and to define the large `enum cgen_insn_type` namespace that gives every concrete M32C instruction encoding/form a stable symbolic ID.

Important visible symbols/configuration:
- Include guard `M32C_OPC_H` and `extern "C"` wrapper indicate this header is shared across C/C++ consumers.
- Dependencies are CGEN runtime headers: `cgen/basic-modes.h` and `cgen/basic-ops.h`, needed for generated semantic machinery such as `ext`/`trunc`.
- Disassembly hashing is intentionally disabled as a discriminator: `CGEN_DIS_HASH_SIZE 1` and `CGEN_DIS_HASH(buf, value) 0`. The comment explains this is because operand bits consume too much of the opcode space for the default hash to be useful.
- `CGEN_VERBOSE_ASSEMBLER_ERRORS` and `CGEN_VALIDATE_INSN_SUPPORTED` enable stricter/clearer assembler behavior.
- `extern int m32c_cgen_insn_supported (CGEN_CPU_DESC, const CGEN_INSN *);` is the visible feature/support gate used when validating whether a decoded/generated instruction is supported for the selected CPU descriptor.
- Assembler-side mnemonic hashing is large and target-specific: `CGEN_ASM_HASH_SIZE 0xffff` and `CGEN_ASM_HASH(mnem) m32c_asm_hash((mnem))`; the hash implementation is not visible here.

The huge `cgen_insn_type` enum is the core data payload in this chunk. Each constant names one exact instruction form, not just a mnemonic. The names encode operation, width, encoding style, and operand addressing modes, e.g. patterns like:
- operation/family: `EXTZ`, `EXTS`, `XOR`, `TST`, `SUBX`, `STZ`, `STNZ`, `SHL`, `SHA`, `ROT`, `RORC`, `ROLC`, `PUSH`, `POP`, `OR`, `SBB`
- operand width/domain: `16`, `32`, `B`, `W`, `L`
- encoding style: `PREFIXED`, `UNPREFIXED`, `BASIC`, `IMM_G`, `IMM4_Q`
- addressing forms: `RN_DIRECT`, `AN_DIRECT`, `AN_INDIRECT`, `AN_RELATIVE`, `SB_RELATIVE`, `FB_RELATIVE`, `ABSOLUTE`

Integration role:
- Other generated opcode/assembler/disassembler tables almost certainly index by these enum values.
- The support validator and CGEN decode/encode paths use these IDs to map binary encodings to semantic/printing logic.
- Because the names distinguish addressing forms explicitly, this enum is also a compact catalog of the target’s instruction-form explosion.

Risks and maintenance notes:
- The file is marked `DO NOT EDIT`; manual changes will be overwritten by CGEN regeneration.
- Enum values are positional. Reordering or generation drift can break consumers that persist or assume numeric enum identities.
- The single-bucket disassembly hash likely trades lookup speed for correctness/simplicity; performance-sensitive decode paths depend heavily on later filtering.
- The identifiers are extremely long and numerous, which increases compile-time pressure and makes debugging/switch statements noisy.
- This chunk is only a partial view and ends mid-enum, so any downstream declarations, helper macros, or table prototypes are not visible here.

Study notes:
- Read these enum names as a grammar for M32C encodings: mnemonic -> data width -> encoding prefix state -> source form -> destination form.
- `AN/SB/FB` relative forms appear repeatedly; they are worth mapping first because they dominate addressing-mode combinations.
- The presence of both `BASIC` and fully elaborated forms suggests CGEN emits compact register/direct cases separately from displacement/absolute forms.
- For repository research, pair this header with the generated opcode tables and any `m32c_asm_hash`/support-check implementation to understand how these IDs are consumed.

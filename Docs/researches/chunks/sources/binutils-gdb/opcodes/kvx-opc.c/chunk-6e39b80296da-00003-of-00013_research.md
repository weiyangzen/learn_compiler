## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a dense opcode-definition table for KVX `kv3_v1` instructions. It does not show executable logic; instead it enumerates instruction encodings used by binutils opcode consumers. The visible portion is dominated by floating-point/MAU ops (`ffma*`, `ffms*`, `fmul*`, `fsbf*`, `fixed*`, `float*`), load/store forms (`lbs`, `lbz`, `ld`, `lhs`, `lhz`, `lq`, `lws`, `lwz`, `lo`), integer/logical ops (`ior*`, `land*`, `lnand*`, `lior*`, `lni*`, `insf`, `make`, `maxd`), and a few control/system/cache ops (`get`, `goto`, `icall`, `igoto`, `loopdo`, `i1inval*`).

Important symbols and configuration visible here:
- Each entry is a struct-like descriptor with `.as_op`, `.codewords`, `.wordcount`, `.coding_size`, `.bundling`, `.format`, `.rclass`, and `.fmtstring`.
- `.codewords` pairs raw opcode values with masks and mode/resource flags such as `kvxOPCODE_FLAG_MODE64`, `kvxOPCODE_FLAG_MODE32`, `kvxOPCODE_FLAG_IMMX0`, `kvxOPCODE_FLAG_IMMX1`, and unit tags like `..._MAU`, `..._LSU`, `..._ALU`.
- Operand decoding is delegated through referenced operand descriptors like `kv3_v1_registerw_opnd`, `kv3_v1_registerz_opnd`, `kv3_v1_signed10_opnd`, `kv3_v1_upper27_lower10_opnd`, `kv3_v1_extend27_upper27_lower10_opnd`, `kv3_v1_rounding_opnd`, `kv3_v1_silent_opnd`, `kv3_v1_variant_opnd`, and `kv3_v1_lsucond_opnd`.
- Multiword immediate encodings follow a strong pattern: `simple` = 32-bit single word, `double` = 64-bit with `IMMX0`, `triple` = 96-bit with `IMMX0` + `IMMX1`.
- `.bundling` couples the opcode to execution resources/reservations, e.g. `Bundling_kv3_v1_MAU`, `..._LSU`, `..._LITE`, `..._TINY`, `..._BCU`, plus `_X`/`_Y` variants for extended encodings.

Dependencies and integration role:
- This table clearly depends on operand-definition symbols and bundling/reservation enums declared elsewhere in the KVX opcode backend.
- The structure is suited for assembler/disassembler/decoder generation: `as_op` provides mnemonic spelling, `format` provides operand interpretation, `fmtstring` provides assembly pretty-printing, and opcode/mask pairs provide matching/encoding metadata.
- Resource annotations imply downstream scheduling or bundle-validation logic also consumes this table, not just parsing/disassembly.

Risks and maintenance concerns:
- The table is highly repetitive, so copy/paste or generator bugs would be hard to spot: wrong mask, wrong bundling class, or wrong operand descriptor could silently misencode an instruction family.
- Variant families must stay internally consistent across `simple`/`double`/`triple` and register/immediate forms; this chunk shows many near-identical rows where one wrong flag or operand helper would break only a narrow form.
- Dotted mnemonics like `fmulwc.c`, `fsbfdc.c`, `fsbfwc.c` indicate spelling-sensitive aliases; assembler parsing must match these strings exactly.
- Because this is only a chunk, the surrounding array/type definition and any generation provenance are not visible, so validation strategy cannot be confirmed from the prompt alone.

Study notes:
- Read families horizontally: the same mnemonic usually appears as register-register, immediate-small, extended-immediate, and rounded/silent variants.
- The operand helper names encode bit-layout intent; `upper27_lower10`, `extend27_*`, `offset27`, `pcrel27`, `splat32`, and `stopbit*` are the quickest way to understand encoding differences.
- Bundling names map roughly to hardware units: `MAU` for multiply/FP-style ops, `LSU` for loads/cache ops, `ALU`/`LITE`/`TINY` for scalar logic, `BCU` for branch/control, `TCA` for tensor/array-style ops.

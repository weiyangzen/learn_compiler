## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a dense slice of KVX opcode metadata: repeated table entries describe how individual mnemonics are encoded, decoded, printed, and resource-classified. The visible entries cover many families: integer add/addx variants, atomic LSU ops (`aladd*`, `alclr*`, `ald/alw`, `asd/asw`), bitwise/logical ops (`and*`, `eor*`), comparisons/conditional moves, cache-control ops (`dflush*`, `dinval*`, `dpurge*`, `dtouch*`), dot-product/CRC instructions, and a large floating-point/MAU block (`fadd*`, `ffma*`, `fmul*`, `fcomp*`, conversions).

Important symbols and configuration are the per-opcode fields:
- `.as_op`: assembler mnemonic, sometimes with suffixes like `.c`.
- `.codewords`: one or more machine words with `.opcode`, `.mask`, and `.flags`.
- `.wordcount` / `.coding_size`: distinguish 32-bit simple, 64-bit double, and 96-bit triple encodings.
- `.bundling`: execution-slot and reservation metadata, e.g. `Bundling_kv4_v1_TINY`, `LSU`, `MAU`, `BCU`, plus matching `Reservation_*`.
- `.format`: ordered operand descriptors such as `kv4_v1_registerw_opnd`, `kv4_v1_upper27_lower5_opnd`, `kv4_v1_pcrel27_opnd`, `kv4_v1_rounding_opnd`, `kv4_v1_silent_opnd`.
- `.fmtstring`: textual assembly rendering template.

Dependencies visible in the chunk are entirely table-driven: these entries rely on operand descriptor objects, opcode flag constants (`kvxOPCODE_FLAG_MODE64`, `MODE32`, `IMMX0`, `IMMX1`, `ALU`, `LSU`, `MAU`), and bundling/reservation enums defined elsewhere. The integration role is central for assembler/disassembler behavior and likely also instruction legality/scheduler validation: a consumer can match bits against `.mask`, select the right variant, decode operands through `.format`, and print through `.fmtstring`.

Main risks in this slice are table-maintenance risks rather than algorithmic ones:
- Heavy repetition makes mask/opcode copy-paste mistakes plausible.
- Simple/double/triple variants must stay aligned on mnemonic, operand order, and immediate-extension semantics.
- Bundling/reservation mismatches could create backend scheduling bugs even when encoding is correct.
- Similar opcode families (`addw` vs `addx*w`, `comp*` vs `fcomp*`, signed vs unsigned, splat vs non-splat) are easy to confuse.
- Multiword immediate encodings (`upper27_lower5`, `upper27_lower10`, `extend27_*`) are especially error-prone.

Study notes:
- The chunk shows a clear naming convention: suffixes like `simple`, `double`, `triple` mirror encoding width; operand-type suffixes encode the form.
- Immediate-bearing variants often add `IMMX0`/`IMMX1` flag words and switch bundling from base classes to `_X` / `_Y`.
- Resource class shifts are meaningful: ALU/TINY or LITE for scalar ops, LSU for memory/cache/atomic ops, MAU for multiply/floating-point, BCU for branches.
- Floating-point entries encode extra modifiers through operand descriptors rather than separate mnemonics: `rounding`, `silent`, `conjugate`, `multransm_multransl`, etc.
- This is a generated-looking declarative ISA database; if researching behavior, group by operand pattern and execution class rather than by mnemonic alone.

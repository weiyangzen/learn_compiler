## `sources/binutils-gdb/opcodes/m32c-opc.h`

This chunk is the tail of the M32C opcode-definition header, centered on two things: the end of the `CGEN_INSN_TYPE` instruction-id enum and the operand field container `struct cgen_fields`. It appears to be CGEN-generated metadata rather than handwritten logic.

Purpose:
- `CGEN_INSN_TYPE` assigns stable enum IDs to every recognized M32C instruction form visible here, including a very large cross-product of `ADD*`, `ADCF*`, `ABS*`, control-flow, stack, and system instructions.
- The long enum names encode mnemonic, operand width, encoding size, prefix state, and addressing modes directly in the identifier.
- `struct cgen_fields` is the decoded/encodable operand payload used before insertion or after extraction of instruction bits.

Important symbols/configuration:
- `CGEN_INSN_TYPE`: visible tail includes hundreds of concrete instruction variants plus pseudo/sentinel entries like `M32C_INSN_SRCIND`, `M32C_INSN_DESTIND`, and `M32C_INSN_SRCDESTIND`.
- `#define CGEN_INSN_INVALID M32C_INSN_INVALID`: establishes the invalid/sentinel opcode ID.
- `#define MAX_INSNS ((int) M32C_INSN_SRCDESTIND + 1)`: total instruction count is derived from the final enum member, so enum order is ABI-relevant to table indexing.
- `struct cgen_fields`: holds raw fields such as generic bit slices (`f_8_8`, `f_16_4`, etc.), typed register selectors (`f_src16_rn`, `f_dst32_rn_unprefixed_HI`), immediates (`f_imm_8_s4`, `f_imm3_S`), displacements (`f_dsp_*`), bit-addressing fields, labels, and conditions.
- `CGEN_INIT_PARSE/INSERT/EXTRACT/PRINT`: currently empty macros, so this header does not perform default field initialization itself.

Dependencies and integration role:
- This header defines the shared schema consumed by CGEN-based opcode tables, parsers, extractors, inserters, printers, assemblers, and disassemblers for the M32C target.
- The `extern "C"` guard at the end shows it is meant to be includable from both C and C++ code.
- The field names imply tight coupling to instruction-description tables and encode/decode routines elsewhere; this file provides identifiers and storage layout, not behavior.

Risks:
- Enum ordering is fragile: changing or inserting members changes numeric IDs and therefore any table indexed by `CGEN_INSN_TYPE`.
- The huge generated identifier set is difficult to audit manually; addressing-mode mistakes are likely to be systematic rather than isolated.
- `struct cgen_fields` uses `long` for all fields, so host-width assumptions may matter across 32-bit vs 64-bit builds.
- Empty `CGEN_INIT_*` macros mean callers must ensure zeroing/initialization elsewhere; stale field data could leak between decode/encode paths if not handled.

Study notes:
- The naming convention is the main guide to understanding the instruction space: e.g. `ADD32_L_16_16_UNPREFIXED_32_UNPREFIXED_SRC32_..._DST32_...` encodes width, format length, prefixing, source kind, and destination kind.
- The `f_dsp_*`, `f_lab_*`, and `f_cond*` fields show the target supports many displacement widths and multiple jump/condition encodings.
- This chunk only shows declarations/schema; semantics, table contents, and actual encode/decode logic are outside the visible prompt.

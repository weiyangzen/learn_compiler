## `sources/binutils-gdb/opcodes/frv-opc.c`

Purpose: machine-generated FR-V opcode implementation for CGEN. It combines ISA classification helpers, VLIW packing/constraint logic, instruction format descriptors (`CGEN_IFMT`), full opcode tables, macro-insn tables, and CPU-descriptor initialization.

Important symbols/configuration:
- `frv_is_branch_major`, `frv_is_float_major`, `frv_is_media_major` and the `*_insn` wrappers classify instructions by per-machine major opcode attributes.
- `fr400_allowed_vliw`, `fr500_allowed_vliw`, `fr550_allowed_vliw` encode legal execution-unit slot combinations; subsets are implicitly allowed.
- `fr{400,450,500,550}_unit_mapping` remap abstract instruction units (`UNIT_IALL`, `UNIT_FM01`, etc.) to machine-realizable units.
- `frv_vliw_reset` selects the active VLIW table and unit mapping from `mach`; `frv_vliw_add_insn` is the central packer/validator.
- Constraint helpers are machine-specific: `fr400_check_insn_major_constraints`, `fr450_check_insn_major_constraints`, `fr500_check_insn_major_constraints`, `fr550_check_insn_major_constraints`.
- `spr_valid` hard-bounds special register numbers to `[0,4095]`.
- `frv_cgen_insn_opcode_table` is the main generated opcode database; `frv_cgen_macro_insn_table` and `frv_cgen_macro_insn_opcode_table` hold aliases like `nop`, `ret`, `cmp`, `mov`.
- `frv_cgen_init_opcode_table` wires opcode/macro tables, regex builders, hash functions, and field sizing callbacks into `CGEN_CPU_DESC`.

Dependencies:
- Heavy CGEN integration via `frv-desc.h`, `frv-opc.h`, `opintl.h`, `CGEN_INSN_*`/`CGEN_IFMT`/`CGEN_OPCODE`.
- Uses BFD machine IDs from `bfd.h`/`elf/frv.h`.
- Memory/error helpers come from `libiberty.h` (`xmalloc`) and opcode error handling (`opcodes_error_handler`).

Integration role:
- This is the core FR-V assembler/disassembler metadata layer. Assemblers use the syntax/opcode tables and macro expansions; disassemblers use the same tables plus hashing and regex metadata; VLIW-aware assembly validation comes directly from the packing code here.

Risks:
- Generated file: manual edits are brittle and likely overwritten.
- Several rules depend on enum ordering/ranges (`major >= ... && major <= ...`, arithmetic in `match_unit`), so descriptor regeneration must preserve enum layout.
- `add_next_to_vliw` relies on sorted VLIW tables and contiguous equal prefixes; table corruption would silently break packing.
- `bfd_mach_frv` is treated specially in packing failure paths, which can mask invalid combinations.
- Duplicate or near-duplicate VLIW rows and many hand-encoded magic constants increase review difficulty.

Study notes:
- Read the file in layers: classification helpers -> VLIW packing -> `CGEN_IFMT` format descriptors -> opcode entries -> macro alias wiring.
- The large opcode table is mostly data: syntax template + format pointer + base encoding constant.
- The real behavioral logic is concentrated in `frv_vliw_add_insn`, `match_unit`, and the machine-specific constraint checks.

## `sources/binutils-gdb/opcodes/frv-opc.h`

Purpose: generated public header for the FR-V opcode layer. It exposes disassembly hash configuration, VLIW state/entry points, the instruction enum space, and the parsed field container used by CGEN encode/decode paths.

Important symbols/configuration:
- Overrides disassembly hashing with `CGEN_DIS_HASH_SIZE 128` and `CGEN_DIS_HASH(buffer, value) (((value) >> 18) & 127)`, so FR-V dispatch keys off bits 18..24.
- `CGEN_VERBOSE_ASSEMBLER_ERRORS` enables richer assembler diagnostics.
- `FRV_VLIW_SIZE` is `8`, matching the widest FR550 packet; `PAD_VLIW_COMBO` pads shorter table rows with `UNIT_NIL`.
- `FRV_VLIW` stores active packet state: next slot, violation flag, machine/ELF flags, unit mapping, current legal combo row, and per-slot majors/instruction pointers.
- Public APIs: `frv_vliw_reset`, `frv_vliw_add_insn`, ISA classifiers, `spr_valid`.
- `enum cgen_insn_type` gives stable numeric IDs for every FR-V instruction and alias target, ending at `FRV_INSN_FNOP`; `MAX_INSNS` derives from that endpoint.
- `struct cgen_fields` is the operand/field scratch structure used before insertion and after extraction; it mirrors the architecture’s operand taxonomy.

Dependencies:
- Relies on CGEN core types such as `CGEN_ATTR_VALUE_ENUM_TYPE`, `CGEN_INSN`, and `CGEN_FIELDS`.
- Coupled directly to the generated `.c` file through enum values, field names, and VLIW/unit conventions.

Integration role:
- This header is the ABI surface for FR-V opcode consumers inside opcodes/binutils. Anything assembling, disassembling, or validating FR-V packets must include it.

Risks:
- Very large generated enum/field namespace; downstream code may accidentally depend on numeric ordering.
- `MAX_INSNS` is tied to the last enum constant, so insertion/reordering in regeneration affects table sizing.
- The header exposes structural details (`FRV_VLIW`, `cgen_fields`) rather than opaque APIs, which tightens coupling.

Study notes:
- Use this file as the map for the `.c`: it tells you what runtime state exists and which functions are meant to be called externally.
- The disassembly hash override is easy to miss but important for decode performance and table layout assumptions.

## `sources/binutils-gdb/opcodes/ft32-dis.c`

Purpose: FT32 disassembler implementation. It reads one 32-bit instruction, optionally expands “shortcode” dual-ops, and prints assembly text using the opcode metadata table.

Important symbols/configuration:
- `sign_extend(int bit, int value)` performs manual sign extension from a named sign bit.
- `ft32_opcode1` is the main decoder/printer for one logical instruction word:
  - linearly searches `ft32_opc_info` for `(iword & mask) == bits`,
  - prints mnemonic and optional width suffix from `dw`,
  - walks a bitmask of abstract fields (`oo->fields`) and prints operands field-by-field.
- Special operand decoding cases include:
  - `FT32_FLD_CBCRCV`: condition-code decoding into textual predicates (`nz`, `z`, `ae`, etc.),
  - `FT32_FLD_RIMM`: either register or signed immediate depending on bit `0x400`,
  - `FT32_FLD_PA` / `FT32_FLD_AA`: absolute/partial addresses printed via `info->print_address_func`.
- `ft32_opcode` handles bundled shortcodes by calling `ft32_decode_shortcode` and printing two sub-ops separated by `"; "`.
- `print_insn_ft32` is the disassembler entry point: read 4 bytes, emit raw hex word, disassemble, return fixed length `4`.

Dependencies:
- Opcode metadata/types/macros from `opcode/ft32.h` and `ft32_opc_info`.
- Standard binutils disassembler interface via `disassemble_info`, `read_memory_func`, `memory_error_func`, `fprintf_func`, `bfd_getl32`.

Integration role:
- This is the FT32 target hook used by generic disassembly frontends. It is table-driven and intentionally keeps ISA-specific formatting out of the generic layer.

Risks:
- Instruction lookup is linear over `ft32_opc_info`; acceptable for small tables, but not scalable.
- `sign_extend` uses `1 << bit` on `int`; safe for the current bit sizes shown, but brittle if reused for wider fields.
- Output formatting is tightly coupled to field-bit constants and special-case condition decoding; table/schema changes require printer updates.
- `addr` is marked unused in `ft32_opcode` but is cast back for shortcode decode, so the signature is semantically relevant.

Study notes:
- Start with `ft32_opc_info` to understand what `fields`, `mask`, and `bits` mean; then read `ft32_opcode1`.
- The field loop uses `lobit = f & -f`, so field constants are intended as bit flags, not ordinal enums.

## `sources/binutils-gdb/opcodes/ft32-opc.c`

Purpose: static FT32 opcode metadata table. It defines the mnemonic set, decode masks, fixed bit patterns, suffix behavior, and operand-field composition consumed by the disassembler (and likely assembler-side logic elsewhere).

Important symbols/configuration:
- `const ft32_opc_info_t ft32_opc_info[]` is the sole payload.
- Each entry encodes:
  - mnemonic string,
  - `dw` flag controlling `.b/.s/.l` suffix printing,
  - `mask` and `bits` for recognition,
  - `fields` bitmask describing operand extraction/format order.
- Examples:
  - simple fixed forms: `nop`, `return`, `reti`, `halt`;
  - ALU/register-immediate family reusing `FT32_FLD_R_D|FT32_FLD_R_1|FT32_FLD_RIMM`;
  - control-flow forms using `FT32_FLD_PA`, `FT32_FLD_CBCRCV`, `FT32_FLD_CR`, `FT32_FLD_R_2`.
- The sentinel `{ NULL, 0, 0, 0, 0 }` terminates table scans.

Dependencies:
- Entirely dependent on `opcode/ft32.h` for `ft32_opc_info_t` and all `FT32_FLD_*` layout constants.

Integration role:
- Serves as the authoritative decode specification for FT32. `ft32-dis.c` linearly matches against this table and prints operands according to its `fields`.

Risks:
- Entry order matters because decode stops at the first matching row; more-specific masks must appear before broader aliases.
- No comments explain precedence or overlapping encodings, so regressions are easy if entries are reordered.
- The table mixes architectural instructions and built-in helper/memory ops (`memcpy`, `strlen`, `streamin/out`), which may deserve extra scrutiny during ISA changes.

Study notes:
- Read the table as declarative decode rules rather than executable logic.
- When investigating a printed operand sequence, map the `fields` bitmask back to the switch cases in `ft32_opcode1`.

## `sources/binutils-gdb/opcodes/h8300-dis.c`

Purpose: H8/300-family disassembler. It preprocesses the opcode table into length-tagged entries, then performs nibble-oriented pattern matching and pretty-printing for H8, H8H, and H8S variants.

Important symbols/configuration:
- `struct h8_instruction` caches opcode pointer plus precomputed instruction length in bytes.
- `bfd_h8_disassemble_init` walks `h8_opcodes`, counts nibbles until terminator `E`, asserts even nibble counts, and builds `h8_instructions`.
- `extract_immediate` decodes immediates/displacements by operand class/size, including special scaling for `DISP2` and `mova`/size-dependent addressing.
- Register name tables:
  - `regnames` for byte registers,
  - `wregnames` for word registers,
  - `lregnames` for long/pointer registers,
  - `cregnames` for control registers.
- `print_one_arg` centralizes operand rendering for immediates, registers, autoinc/dec, indirection, absolute, PC-relative, displacement/indexed, control, CCR/EXR/MAC, etc.
- `bfd_h8_disassemble` is the main matcher:
  - lazily initializes the sorted-length side table,
  - reads up to the maximum available bytes,
  - scans candidate opcodes and matches nibble-by-nibble against `q->data.nib`,
  - fills `regno`, `dispregno`, `cst`, `cstlen`,
  - emits special-case renderings for `ldm.l`, `stm.l`, `rte/l`, `rts/l`, `mova`, and `adds`/`subs`,
  - otherwise prints generic operands from `q->args.nib`.
- Entry points `print_insn_h8300`, `print_insn_h8300h`, `print_insn_h8300s` differ only by machine mode argument.

Dependencies:
- Opcode descriptors and operand encoding taxonomy from `opcode/h8300.h`.
- Binutils disassembly interface from `disassemble.h`.
- Uses `opintl.h` for translated diagnostics and `libiberty.h` for `xmalloc`.
- Relies on many operand-class macros/functions: `MODE`, `SIZE`, `OP_KIND`, `OP_SIZE`, `O(...)`, `startswith`, `OPCODES_ASSERT`.

Integration role:
- This is the H8 family’s target-specific decoder/printer behind generic objdump/disassembler calls. It bridges the nibble-encoded opcode specification to textual assembly.

Risks:
- Decoder is stateful via global `h8_instructions` and static `init`; not thread-friendly as written.
- Matching is linear and can be expensive for dense tables.
- Many semantic cases are hard-coded by mnemonic string comparison (`strcmp`, `startswith`), which makes behavior sensitive to opcode naming.
- Some sign-extension behavior is explicitly disabled (`#if 0` in `extract_immediate` for `L_16`), so consumers must verify whether displayed immediates match assembler expectations.
- Fallback output `.word H'%x,H'%x` loses longer undecoded instruction context.

Study notes:
- This file is easier to understand if you read it as a tiny interpreter over the nibble DSL defined in `opcode/h8300.h`.
- The real decode contract is split across `q->data.nib` for matching and `q->args.nib` for printing; the disassembler fills operand arrays first, then renders from the argument schema.

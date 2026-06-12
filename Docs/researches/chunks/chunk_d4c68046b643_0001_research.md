# Chunk Research: chunk_d4c68046b643_0001

Source: `sources/newlib-cygwin/winsup/cygwin/udis86/itab.c`
Line range: 1-7045

## Scope

This chunk covers the generated udis86 instruction decode tables from the start of `itab.c` through the first 747 entries of `ud_itab[]`. The file begins with a generator warning, includes `winsup.h` and `decode.h`, defines the local `GROUP(n)` tag helper, defines all lookup-table arrays used by the decoder, publishes the root table and lookup-table registry, defines operand shorthand macros, and starts the public instruction metadata array.

The chunk ends inside `const struct ud_itab_entry ud_itab[]`: line 7045 is entry `/* 0746 */`, so later instruction entries, the closing brace for `ud_itab[]`, and `ud_mnemonics_str[]` are outside this chunk.

## APIs And Data Exports

- `GROUP(n)` is a private macro that encodes a lookup-table reference by setting bit `0x8000` on a table-list index. Decoder code strips this bit before indexing `ud_lookup_table_list`.
- `static const uint16_t ud_itab__1[]` through `static const uint16_t ud_itab__1132[]` are generated internal lookup tables. Their elements are either direct instruction indices into `ud_itab[]`, zero for invalid/missing decode paths, or `GROUP(...)` references to another lookup table.
- `const uint16_t ud_itab__0[]` is the exported root primary-opcode table. It has 256 slots for one-byte opcodes; direct values index `ud_itab[]`, while grouped values dispatch into extension tables such as `0f`, x87, `/reg`, `/rm`, mode, operand-size, address-size, vendor, and SSE-prefix tables.
- `const struct ud_lookup_table_list_entry ud_lookup_table_list[]` publishes all 1,133 lookup tables, indexed `000` through `1132`. Each entry binds a `uint16_t` table pointer, a `UD_TAB__OPC_*` discriminator, and a short metadata string such as `"table0"`, `"0f"`, `"/reg"`, `"/mod"`, `"/sse"`, `"intel"`, or `"amd"`.
- Operand shorthand macros `O_*` map generated operand names to `struct ud_itab_entry_operand` initializers, pairing `enum ud_operand_code` values with `enum ud_operand_size` values. Examples include `O_Eb`, `O_Gv`, `O_Mq`, `O_ST0`, `O_sIz`, and `O_NONE`.
- `const struct ud_itab_entry ud_itab[]` begins at line 6298. Entries in this chunk run from `/* 0000 */` through `/* 0746 */`. Each entry stores a mnemonic code, up to three operand descriptors, and a prefix-constraint bitmask.

The declared shapes of these exports come from `decode.h`: `struct ud_lookup_table_list_entry` contains `table`, `type`, and `meta`; `struct ud_itab_entry` contains `mnemonic`, `operand1`, `operand2`, `operand3`, and `prefix`.

## Control Flow

There are no executable functions in this chunk. Runtime control flow is table-driven by `decode.c`.

The decoder starts with `ud_lookup_table_list[0]`, which points at `ud_itab__0`. A selected table slot containing a non-`GROUP` value is passed to `decode_insn()` as an index into `ud_itab[]`. A selected table slot containing `GROUP(n)` is resolved by masking off `0x8000`, loading `ud_lookup_table_list[n]`, computing a new index according to that table's `UD_TAB__OPC_*` type, and recursing until a direct instruction index is reached.

The visible table types drive these decisions:

- `UD_TAB__OPC_TABLE`: consume another opcode byte and index a 256-entry opcode table.
- `UD_TAB__OPC_MOD`: choose memory/register form using ModRM `mod`.
- `UD_TAB__OPC_MODE`: choose non-64-bit versus 64-bit decoding mode.
- `UD_TAB__OPC_OSIZE`: choose by effective operand size.
- `UD_TAB__OPC_ASIZE`: choose by effective address size.
- `UD_TAB__OPC_X87`: choose an x87 register opcode by `modrm - 0xC0`.
- `UD_TAB__OPC_VENDOR`: choose AMD or Intel interpretation, with `UD_VENDOR_ANY` selecting the first valid slot.
- `UD_TAB__OPC_RM` and `UD_TAB__OPC_REG`: choose by ModRM `rm` or `reg`.
- `UD_TAB__OPC_SSE`: delegate to SSE prefix selection.
- `UD_TAB__OPC_3DNOW`: delegate to the 3DNow immediate-opcode path.

Within this chunk, the root table maps common one-byte opcodes and extension groups into entries that start with arithmetic, segment, system, SSE/MMX/3DNow, conditional move, setcc, bit operation, x87, stack, jump, string, and immediate arithmetic instruction forms.

## State And Invariants

- All chunk-local lookup arrays are `const`; there is no mutable state here.
- `ud_itab__0`, `ud_lookup_table_list`, and `ud_itab` are externally visible constant tables consumed by the udis86 decoder.
- Direct table values must remain valid indexes into the complete `ud_itab[]` array, including entries outside this chunk. The root table already references instruction indices as high as `1450`, while this chunk only contains entries through `0746`.
- `GROUP(n)` values must remain valid indexes into `ud_lookup_table_list[]`. This chunk defines and registers table indices through `1132`.
- Lookup-table array lengths are implicit. Correctness depends on matching each table's length to the indexing expression used for its type: 256 for opcode tables, 8 for `/reg` and `/rm`, 2 for `/mod` or `/m` where used, 3 for address/operand-size dispatches, 4 for SSE-prefix tables in many cases, and larger x87 tables for `modrm - 0xC0`.
- Zero entries are semantic invalid/missing decode targets, not null pointers. Since `ud_itab[0]` is `UD_Iinvalid`, zeros intentionally decode as invalid instruction entries.
- Prefix flags such as `P_aso`, `P_oso`, `P_rexw`, `P_rexr`, `P_rexx`, `P_rexb`, `P_inv64`, `P_def64`, `P_str`, and `P_seg` are bitmasks defined in `decode.h`. The decoder later interprets them for mode validity, default 64-bit behavior, prefix acceptance, operand sizing, segment semantics, and string-instruction handling.

## Dependencies

- `winsup.h` supplies platform/build basics and fixed-width integer availability for Cygwin.
- `decode.h` supplies the prefix flag macros, operand code and size enums, table and instruction-entry struct declarations, and extern declarations for the generated tables.
- `itab.h`, included by `decode.h`, supplies `enum ud_table_type` and `enum ud_mnemonic_code`.
- `decode.c` is the main consumer of `ud_itab__0`, `ud_lookup_table_list`, and `ud_itab`; it performs recursive table dispatch and operand construction.
- Operand codes and sizes used by the `O_*` shorthand macros are interpreted by `decode.c` operand decoding logic.
- `ud_mnemonics_str[]` is not in this chunk, but the mnemonic codes stored in `ud_itab[]` depend on that later generated string table for formatting elsewhere.

## Risks

- The source is generated by `udis86:scripts/ud_itab.py` and marked "do no edit"; hand edits risk drifting from the generator and breaking hidden index contracts.
- Table references are compact integer encodings. A single off-by-one in any `GROUP(n)` or direct instruction index can silently route an opcode to the wrong table or wrong instruction form.
- The `0x8000` group marker assumes lookup-table indexes stay below `0x8000`. Current indexes are far below that, but the encoding is a hard limit.
- Table lengths are not stored alongside arrays. If a table's type in `ud_lookup_table_list[]` does not match the array shape, decoder indexing can read past the intended initializer.
- The chunk boundary splits `ud_itab[]`, so validating direct instruction indexes or array closure requires later chunks.
- Some semantic distinctions are encoded only through prefix flags and operand-size macros, not through named code paths. Misclassifying a flag such as `P_inv64`, `P_def64`, or `P_rexw` changes decode validity or operand width.
- Vendor dispatch treats `UD_VENDOR_ANY` by selecting a valid slot based on zero/nonzero table entries. Tables using zero as `UD_Iinvalid` must preserve that convention.

## Unresolved Cross-Chunk References

- `ud_itab[]` continues after line 7045 with entries `0747` through the final instruction entry. Many lookup tables in this chunk reference those later indices.
- The closing brace and complete size of `ud_itab[]` are outside this chunk.
- `ud_mnemonics_str[]` begins later in the file and is outside this chunk; mnemonic display consistency cannot be checked here.
- Any generated footer, later macros, or compile-time declarations after line 7045 are outside this chunk.
- Decoder behavior is visible through `decode.c`, but this chunk does not include the implementation of `decode_insn()`, `decode_ext()`, `decode_ssepfx()`, or operand construction beyond the dependencies noted above.

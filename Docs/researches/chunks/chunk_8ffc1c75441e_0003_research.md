# Chunk Research: chunk_8ffc1c75441e_0003

Source: `sources/valgrind/VEX/priv/guest_s390_toIR.c`
Line range: 18289-20808

## Scope

This chunk covers the end of the S390 instruction decoder in VEX. It begins inside the tail of `s390_decode_2byte_and_irgen`, contains the full 4-byte and 6-byte opcode dispatchers, handles Valgrind "special" instruction preambles, and ends with the public `disInstr_S390` entry point that initializes per-instruction translation state before delegating to the worker decoder.

The code in this range is mostly dispatch glue: it recognizes instruction encodings, extracts fields with format macros, invokes `s390_irgen_*` or `s390_format_*` helpers, and translates decode status into `DisResult` behavior for the VEX dispatcher.

## APIs And Entry Points

- `s390_decode_4byte_and_irgen(const UChar *bytes)` decodes a 4-byte S390 instruction. It constructs a big-endian `UInt ovl`, then tries progressively broader switch keys:
  - `(ovl & 0xff0f0000) >> 16` for RI-format `0xa5xx` and `0xa7xx` immediates, tests, and relative branches.
  - `(ovl & 0xffff0000) >> 16` for many `0xb2xx`, `0xb3xx`, and `0xb9xx` register, control, floating-point, decimal floating-point, crypto, and miscellaneous instructions.
  - `(ovl & 0xff000000) >> 24` for classic 4-byte RX/RS/SI opcodes such as loads, stores, arithmetic, branches, shifts, compare-and-swap, and string/memory forms.
- `s390_decode_6byte_and_irgen(const UChar *bytes)` decodes a 6-byte instruction. It constructs a big-endian `ULong ovl` from the six source bytes shifted into the high 48 bits and dispatches with several masks:
  - `((ovl >> 16) & 0xff00000000ffULL)` for `e3`, `e6`, `e7`, `eb`, `ec`, and `ed` extended opcode families.
  - `(((ovl >> 16) & 0xff0f00000000ULL) >> 32)` for RIL-style `c0`, `c2`, `c4`, `c6`, `c8`, and `cc` families.
  - `(((ovl >> 16) & 0xff0000000000ULL) >> 40)` for SS/SMI/MII families including `MVC`, `NC`, `CLC`, `OC`, `XC`, `TR`, `MVCIN`, `BPRP`, and `BPP`.
  - `(((ovl >> 16) & 0xffff00000000ULL) >> 32)` for selected `e5xx` SSE/SIL/system instructions.
- `s390_decode_special_and_irgen(const UChar *bytes)` handles Valgrind's special instruction payload after the 8-byte preamble. It maps `lr r2,r2`, `lr r3,r3`, `lr r4,r4`, and `lr r5,r5` encodings to `s390_irgen_client_request`, `s390_irgen_guest_NRADDR`, `s390_irgen_call_noredir`, and `s390_irgen_inject_ir`.
- `s390_decode_and_irgen(const UChar *bytes, UInt insn_length, DisResult *dres)` is the central decode orchestrator. It installs the global `dis_res`, detects the special preamble, optionally traces disassembly, delegates to the 2-, 4-, or 6-byte decoder, applies the execute-instruction stop rule, converts specification exceptions to decode status, and emits diagnostic text for failed decodes.
- `disInstr_S390_WRK(const UChar *insn)` computes instruction length from the first byte, initializes a `DisResult`, calls `s390_decode_and_irgen`, and writes the guest instruction address for success or failure.
- `disInstr_S390(...)` is the externally visible S390-to-IR entry point in this chunk. It asserts `VexArchS390X`, initializes global translation context (`guest_IA_curr_instr`, `guest_IA_rel_base`, `irsb`, `sigill_diag`), and calls `disInstr_S390_WRK(guest_code + delta)`.

## Dispatch Coverage

The end of `s390_decode_2byte_and_irgen` visible here handles 2-byte RR opcodes from `0x0f` through `0x3f`. Implemented cases include integer register operations such as `CLCL`, `LPR`, `LNR`, `LTR`, `LCR`, `NR`, `CLR`, `OR`, `XR`, `LR`, `CR`, `AR`, `SR`, `MR`, `DR`, `ALR`, `SLR`, plus floating register loads `LDR` and `LER`; many older floating-point RR operations in this tail are explicitly marked unimplemented.

The 4-byte decoder has dense implemented support for:

- RI immediates: insert, logical immediate, test-under-mask, relative branches, load-halfword immediate, add/multiply/compare immediate.
- Control/system-ish `b2xx` operations where implemented: clock stores, program mask and floating-point-control operations, access-register operations, string search/translate helpers, UTF conversion helpers, `STFLE`, rounding-mode operations, and processor assist instructions.
- Binary and IEEE floating-point register operations in `b3xx`, including sign/load/test/comparison/arithmetic/square-root, fused multiply-add/subtract, conversion helpers, decimal floating-point arithmetic, and DFP support where implemented.
- 64-bit integer, crypto, rotate/bit, population-count, conditional-load/select, and two-/three-register arithmetic/logical operations in `b9xx`.
- Classic RX/RS/SI opcodes for memory/register arithmetic, loads/stores, branch on count/condition, shifts, immediate byte operations, load/store multiple, access-register multiple, compare-and-swap, and character mask operations.

The 6-byte decoder has broad coverage for:

- `e3` RXY memory/register and long-displacement forms, including 64-bit loads/stores/arithmetic, byte/halfword/word variants, logical operations, reverse-load/store, prefetch, high-word access, load-and-trap variants, and atomic load-and-* memory operations.
- `e6` and `e7` vector facilities: vector load/store, element access, shifts/rotates, insert/replicate/generate masks, string/vector compare/search, permute/select/blend, integer arithmetic, Galois-field operations, and vector floating-point operations.
- `eb` RSY/SIY long-displacement forms: load/store multiple, shifts, compare logical under mask, compare-and-swap, branch-on-index, extended compare-and-trap/load-on-condition/store-on-condition, and load-and-* atomics.
- `ec` RIE/RRS/RIS forms: branch relative on index, load-on-condition immediate, rotate/insert selected bits, compare-and-branch/jump/trap immediate, add-immediate-and-keep, and branch/trap formats.
- `ed` RXE/RXF floating-point and decimal floating-point memory forms: load/convert/test/floating arithmetic, shift decimal floating, test data class, and long-displacement float load/store variants.
- `c*`, `d*`, and `e5*` families: RIL relative/load-immediate/load-relative operations, SS string/memory operations, `XC` same-location optimization, branch prediction preloads, and selected SIL/SSE immediate-to-storage operations.

Unsupported architected instructions are represented by `goto unimplemented`, which returns `S390_DECODE_UNIMPLEMENTED_INSN`; unmapped opcode keys fall through to `S390_DECODE_UNKNOWN_INSN`.

## Control Flow

Each decoder follows the same local pattern: build an overlay word, try one or more switch tables, call the appropriate IR generator or format adapter for recognized instructions, and jump to `ok`. Cases marked unimplemented jump to `unimplemented`. If all switch tables miss, the decoder returns `S390_DECODE_UNKNOWN_INSN`.

`s390_decode_and_irgen` first checks for the 8-byte special preamble sequence `18ff 1811 1822 1833`. If present, it forces `insn_length` to `S390_SPECIAL_OP_PREAMBLE_SIZE + S390_SPECIAL_OP_SIZE`, updates `guest_IA_next_instr`, and decodes the following special payload. Otherwise it optionally prints a disassembly when `VEX_TRACE_FE` is enabled, then dispatches by the precomputed instruction length: 2, 4, or 6 bytes. Any other length is a decode error.

After normal decode, `s390_decode_and_irgen` checks the next instruction bytes. If the current `DisResult` still says `Dis_Continue` and the following instruction is an execute form (`0x44` or `0xc6` with low nibble zero in the next byte), it emits the next IA, changes `whatNext` to `Dis_StopHere`, and sets `jk_StopHere = Ijk_Boring`. This intentionally stops a block before an execute instruction that will depend on the current program state.

On successful decode, `s390_decode_and_irgen` calls `is_specification_exception()`. A pending specification exception changes status to `S390_DECODE_SPECIFICATION_EXCEPTION`; otherwise the function returns the decoded instruction length. Failed statuses optionally produce `sigill_diag` output with raw instruction bytes and, for unimplemented/specification-exception cases, a disassembly string.

`disInstr_S390_WRK` computes the S390 instruction length from the two high bits of the first byte: `00` maps to 2 bytes, `01` and `10` to 4 bytes, and `11` to 6 bytes. It initializes `dres` for continuation, calls the central decoder, and then either:

- on failure, writes the current IA back to guest state, sets `dres.len = 0`, `whatNext = Dis_StopHere`, and `jk_StopHere = Ijk_NoDecode`; or
- on success, writes `guest_IA_next_instr` for ordinary `Dis_Continue`, and also for `Dis_StopHere` only when the stop kind is `Ijk_EmWarn` or `Ijk_EmFail`.

## State Mutations

State changed directly in this chunk includes:

- `dis_res`, a global pointer set to the active `DisResult` before any instruction generator runs.
- `guest_IA_next_instr`, normally set from `guest_IA_curr_instr + insn_length`, and reset for special instruction preambles whose logical size is larger than the first decoded instruction length.
- Guest IA in the IR stream via `put_IA(mkaddr_expr(...))` on ordinary success, execute-stop success, emulation warning/failure stops, and decode failures.
- `DisResult` fields: `len`, `whatNext`, `jk_StopHere`, and `hint`.
- `guest_IA_curr_instr`, `guest_IA_rel_base`, `irsb`, and `sigill_diag` in `disInstr_S390`.
- IR side effects produced by the called `s390_irgen_*` helpers and `s390_format_*` wrappers. The specific register/memory/condition-code mutations live outside this chunk.

The dispatchers themselves mostly avoid local persistent state. Their main state is the decoded overlay value (`ovl`) and the extracted operands passed into IR generation.

## Dependencies

This chunk depends heavily on definitions from earlier in `guest_s390_toIR.c` and VEX headers:

- Types and enums: `UChar`, `UInt`, `ULong`, `Addr`, `Long`, `Bool`, `IRSB`, `DisResult`, `VexArch`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, `s390_decode_t`, `S390_DECODE_*`, `Dis_Continue`, `Dis_StopHere`, and `Ijk_*`.
- Operand extractors for instruction formats: `RR_*`, `RI_*`, `RRE_*`, `RRF*_*`, `RRD_*`, `RX*`, `RS*`, `S*`, `RXY*`, `V*`, `RIL_*`, `MII_*`, `SMI_*`, `SSa_*`, `SSE_*`, `SIL_*`, `RIE*_*`, `RRS/RIS` helpers, and related macros.
- Format adapters such as `s390_format_RX`, `s390_format_RS`, `s390_format_RXY`, `s390_format_RSY`, `s390_format_VRX`, `s390_format_VRR*`, `s390_format_VRI*`, `s390_format_RXE0`, `s390_format_RXF`, `s390_format_SSa`, `s390_format_SIL`, and others.
- Hundreds of `s390_irgen_*` instruction generators that produce the actual VEX IR and update condition-code or special state semantics.
- Global translation state and helpers: `guest_IA_curr_instr`, `guest_IA_next_instr`, `guest_IA_rel_base`, `last_execute_target`, `Invalid_execute_target`, `irsb`, `sigill_diag`, `put_IA`, `mkaddr_expr`, `is_specification_exception`, `s390_disasm`, `vex_traceflags`, `VEX_TRACE_FE`, `vex_printf`, `vpanic`, `vassert`, and `UNLIKELY`.
- Special-instruction constants `S390_SPECIAL_OP_PREAMBLE_SIZE` and `S390_SPECIAL_OP_SIZE`.

## Risks And Edge Cases

- The chunk starts in the middle of `s390_decode_2byte_and_irgen`, so the first opcode families and the overlay construction for 2-byte instructions are outside this range.
- The 4-byte and 6-byte switch tables rely on precise masks. A wrong mask or shifted overlay value would silently route opcodes to unknown/unimplemented status or to the wrong format extractor.
- The 6-byte overlay stores the six instruction bytes in the high 48 bits of a `ULong`; all later mask constants and extractors depend on that convention.
- The special preamble path assumes the caller can safely read the full preamble and payload bytes. `disInstr_S390_WRK` initially computes length from only `insn[0]`, then the central decoder overrides `insn_length` after matching the full 8-byte preamble.
- The execute-stop lookahead reads `bytes[insn_length]` and possibly `bytes[insn_length + 1]`. Correctness depends on the dispatcher supplying enough readable bytes beyond the current instruction.
- Many architected operations are intentionally unimplemented. This is different from unknown opcodes: diagnostic behavior can include disassembly for unimplemented instructions, and callers may treat unsupported-but-known instructions differently from invalid encodings.
- The `XC` SS case has a same-location fast path when both storage operands match exactly. That optimization depends on `SSa_b*` and `SSa_d*` extraction correctly identifying aliasing.
- `sigill_diag` failure printing iterates by two-byte units. This matches S390 instruction alignment and lengths, but malformed non-2/4/6 lengths would be risky; the normal length computation prevents that before diagnostics.
- `disInstr_S390_WRK` only advances IA automatically for `Dis_Continue` and for emulation warning/failure stops. Other stop kinds must have been fully prepared by the specific IR generator.
- `guest_IA_rel_base` is updated only when `last_execute_target == Invalid_execute_target`. Cross-chunk execute-instruction handling determines when this base remains pinned across translations.

## Unresolved Cross-Chunk References

- The body and beginning of `s390_decode_2byte_and_irgen` precede this chunk, including earlier RR opcode cases and local overlay setup.
- All instruction semantics live in earlier `s390_irgen_*` and `s390_format_*` helpers. This chunk shows which helper is selected, not the generated IR for each instruction.
- Operand extractor macros and instruction-format definitions are outside this range; the report infers operand roles from macro names visible at call sites.
- The global declarations for `dis_res`, `guest_IA_curr_instr`, `guest_IA_next_instr`, `guest_IA_rel_base`, `irsb`, `sigill_diag`, `last_execute_target`, and special preamble constants are outside this range.
- The higher-level VEX dispatcher that calls `disInstr_S390`, supplies `guest_code`, and guarantees readable bytes for lookahead is outside this chunk.
- The precise lifecycle of `last_execute_target` and execute-relative address handling is only visible through references here; the mutation and reset logic must be read in earlier chunks.

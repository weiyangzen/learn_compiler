# Chunk Research: chunk_4b9811b767b1_0002

Source path: `sources/yasm/modules/objfmts/elf/tests/elf-x86id.asm`
Line range: 22687-26132

## Scope

This chunk is the final slice of the generated NASM-compatible assembly file `elf-x86id.asm`. It starts in the middle of `yasm_x86__parse_check_id` and continues through the function epilogue and file trailer. The function itself begins before this range at line 9127, so this chunk is not independently callable; it contains late dispatch arms, embedded jump tables, shared success and warning/error funnels, and the final `ret`.

The visible code recognizes many x86 instruction/register identifier suffixes by walking a NUL-terminated input string one byte at a time in `ecx`. Successful recognitions write a descriptor pointer or small identifier code into the output record at `edi`, usually with additional numeric encoding and feature/mode flags at `[edi+4]` and `[edi+8]`. Failed partial matches jump to shared scanner labels `.L999`/`.L1005`, which consume the remainder of the identifier and return zero.

## APIs And Entry Points

- The public symbol implemented by this function is `yasm_x86__parse_check_id`; the function prologue and initial top-level dispatch table are outside this chunk.
- This chunk exposes no new global symbols. All labels are local compiler-generated labels used by the surrounding function.
- The function's apparent calling convention, from the prologue outside the range, is:
  - `[ebp+8]` -> output descriptor/result slot, copied to `edi`.
  - `[ebp+12]` -> identifier string cursor, copied to `ecx` and `ebx`.
  - `[ebp+16]` -> parser or diagnostic context, copied to `esi`.
- The visible successful outputs use descriptor tables defined earlier in the file, including `farith_insn`, `farithp_insn`, `fiarith_insn`, `fildstp_insn`, `fldstp_insn`, `fldnstcw_insn`, `fstcw_insn`, `fstsw_insn`, `fnstsw_insn`, `fcmovcc_insn`, `fcom_insn`, `fcom2_insn`, `fbldstp_insn`, `ffree_insn`, `onebyte_insn`, `twobyte_insn`, `threebyte_insn`, `onebytemem_insn`, `twobytemem_insn`, `arith_insn`, `shift_insn`, `shlrd_insn`, `setcc_insn`, `ssess_insn`, `sseps_insn`, `ssessimm_insn`, `ssepsimm_insn`, `ldstmxcsr_insn`, `sldtmsw_insn`, `svdc_insn`, `cyrixsmm_insn`, `str_insn`, `f6_insn`, and `not64_insn`.
- Return values are funneled through shared labels:
  - `.L8696` sets `eax = 1`, for recognized instruction descriptors.
  - `.L8699` sets `eax = 3`, for recognized register-like small integer IDs.
  - `.L8700` sets `eax = 4`, for a recognized special/prefix-like code.
  - `.L8697` sets `eax = 5`, for another small identifier class.
  - `.L8702`/`.L1005` return `eax = 0`, for no recognized identifier or rejected 64-bit-only/invalid cases.
  - `.L9187` reports a 64-bit mode error, stores `not64_insn`, then returns the normal instruction-success code.

## Control Flow

The visible logic is a generated trie over instruction mnemonics. Each arm increments `ecx`, reads `BYTE [ecx]` into `dl`, compares against upper- and lowercase ASCII alternatives, and either continues matching, accepts the NUL terminator, or falls into the shared failure scanner. Optional suffixes are represented by tests where NUL selects one encoding and a following character such as `P`, `R`, `D`, `E`, or condition-code letters selects another.

The first part of the chunk continues floating-point instruction matching. It covers x87 arithmetic and memory forms, including `f*` families that map into `farith_insn`, `farithp_insn`, `fiarith_insn`, `fildstp_insn`, `fldstp_insn`, `fldnstcw_insn`, `fstcw_insn`, `fstsw_insn`, `fnstsw_insn`, `fbldstp_insn`, `ffree_insn`, and related descriptor encodings. Several paths distinguish non-pop and pop variants by accepting an optional `p`/`P` suffix, and reverse variants by accepting an optional `r`/`R` suffix.

The middle of the chunk switches from floating-point families into general x86, system, and SIMD recognizers. It includes jump-table dispatches for compact character classes and recognizes families using `onebyte_insn`, `twobyte_insn`, `threebyte_insn`, `arith_insn`, `shift_insn`, `shlrd_insn`, `sldtmsw_insn`, `cyrixsmm_insn`, `svdc_insn`, `str_insn`, `ldstmxcsr_insn`, SSE scalar/packed descriptor tables, and special register/instruction identifiers. Some paths check `yasm_x86_LTX_mode_bits` to decide whether a spelling is valid only outside 64-bit mode, valid only in 64-bit mode, or should produce a warning.

Two embedded read-only jump tables appear inside this chunk:

- `.L7863` indexes a range beginning at ASCII `L`/`l` and routes to sub-arms for shift/system/SIMD-like spellings.
- `.L7931` indexes a range beginning at ASCII `0` and routes decimal digit/register cases and selected uppercase/lowercase letters.
- `.L8375` and `.L8450` index condition-code spellings for `setcc` variants, sharing terminal labels that write `setcc_insn` encodings.

The final lines consolidate all outcomes. Recognized instructions usually write `[edi]`, `[edi+4]`, and sometimes `[edi+8]`, then jump to `.L8696`. Small recognized identifiers write only `[edi]` and jump to `.L8699`, `.L8700`, or `.L8697`. The epilogue at `.L926` restores `esp`, `ebx`, `esi`, and `edi`, then returns.

## State And Data Effects

- The primary mutable state is the caller-provided output area at `edi`.
  - `[edi]` receives either a pointer to an instruction descriptor table, a small numeric identifier, or `not64_insn`.
  - `[edi+4]` receives a generated numeric opcode/operand encoding for most instruction descriptors.
  - `[edi+8]` receives mode, CPU, operand, or feature flags through shared funnels such as `.L9136`, `.L9130`, `.L9151`, `.L9152`, `.L9153`, `.L9154`, `.L9186`, `.L9148`, `.L9141`, `.L9016`, `.L9024`, `.L9031`, `.L9078`, `.L8826`, and `.L8695`.
- The input cursor `ecx` is advanced destructively inside the function, but the original string pointer is preserved in `ebx` for diagnostics and for digit-derived outputs such as the `.L7911` register-number calculation.
- `eax` is the function return value. It is set only at the shared return funnels or failure path.
- The global `yasm_x86_LTX_mode_bits` is read to gate 64-bit-specific behavior. This chunk does not modify it.
- Diagnostic side effects are possible:
  - `yasm__warning` is called with `LC16`, `LC15`, or `LC13` for identifiers that are ignored, register-only, or instruction-only in 64-bit mode.
  - `yasm__error` is called with `LC14` for identifiers invalid in 64-bit mode; after that, the code writes a `not64_insn` descriptor so downstream handling can continue with an explicit invalid-in-64-bit placeholder.

## Dependencies

- The chunk depends on the `yasm_x86__parse_check_id` prologue, argument setup, top-level dispatch table, and many earlier local labels outside the requested range.
- Instruction descriptor tables and small static objects are defined earlier in this same assembly file. Their exact structure is not described in this chunk, but the visible stores assume the descriptor pointer and numeric fields have stable layouts understood by later Yasm parser code.
- External symbols used here include `yasm_x86_LTX_mode_bits`, `yasm__warning`, and `yasm__error`. The warning/error calls also depend on format strings `LC13`, `LC14`, `LC15`, and `LC16`, which are defined before the function.
- The generated numeric constants written to `[edi+4]` and `[edi+8]` depend on the original `x86id.c` generator/source semantics. This assembly file does not name those bitfields, so auditing their meaning requires the original C source or the instruction table generator.
- The code relies on NASM/Yasm section switching inside a function: `[section .rodata]` for jump tables, then `[section .text]` to resume executable code.

## Risks And Invariants

- The biggest invariant is exact string-trie behavior. A changed comparison, label target, or `inc ecx` can make a valid mnemonic fail, make an invalid spelling match, or change which suffix variant is selected.
- Case-insensitive handling is manual. Each accepted letter typically tests both ASCII uppercase and lowercase; missing one case would create a subtle parser asymmetry.
- The code treats any positive byte after an otherwise complete match as extra input and routes through `.L999`/`.L1005`. The signed byte tests assume the generated input domain and original GCC output; non-ASCII bytes may not behave like a locale-aware parser.
- Shared terminal labels are highly coupled. Many unrelated recognizers jump to labels such as `.L9136` or `.L9186` to fill `[edi+8]`; modifying one funnel affects all paths that share it.
- 64-bit mode checks deliberately split among warning-only, error-plus-placeholder, and outright rejection paths. Changing a jump to `.L9187`, `.L9214`, or `.L9215` would alter user-visible diagnostics and accepted instruction classes.
- Embedded jump table bounds must match the ASCII base subtraction. If table contents, base constants, or `cmp eax, <limit>` drift out of sync, dispatch can jump to the wrong local recognizer.
- This is generated test/source assembly from GCC 3.2.3 output. Hand editing is risky because labels are non-semantic and many empty labels are fall-through anchors for source-level cases.

## Unresolved Cross-Chunk References

- The requested range begins after a store to `[edi+4]` and a jump to `.L9136`; the source mnemonic branch that leads into line 22687 starts in the previous chunk.
- The top-level first-character dispatch table `.L1000`, the function prologue, and earlier local recognizer labels are outside this range.
- Failure labels `.L999` and `.L1005` are defined before this chunk but are used heavily here.
- Descriptor table definitions and string constants are earlier in the file; this chunk only references them.
- The original generated source `x86id.c` or table generator is needed to map every numeric encoding such as `14285313`, `16779264`, or `4096` back to named instruction metadata.
- The caller-side interpretation of return classes `0`, `1`, `3`, `4`, and `5` is outside this chunk and must be read in the parser code that calls `yasm_x86__parse_check_id`.

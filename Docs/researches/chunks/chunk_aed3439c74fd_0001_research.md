# Chunk Research: chunk_aed3439c74fd_0001

Source: `sources/yasm/modules/objfmts/coff/tests/x86id.asm`
Line range: 1-22727

## Scope

This chunk is the first 22,727 lines of a 26,132-line generated NASM-compatible assembly file. The header says it was generated from `x86id.c` by GCC 3.2.3 with Intel syntax and then adjusted for NASM compatibility. It is a COFF test fixture for Yasm's generated x86 instruction identification/parser logic.

The chunk contains:

- External declarations for Yasm helper APIs.
- One mutable global CPU feature mask, `cpu_enabled`.
- Large read-only instruction descriptor tables for many x86 instruction families.
- Complete local helper `x86_new_jmp`.
- Complete exported functions `yasm_x86__parse_insn` and `yasm_x86__parse_cpu`.
- The start and most of exported `yasm_x86__parse_check_id`, but not its end; line 22727 cuts inside a branch for `.L7130`.

## Data and Tables

`cpu_enabled` is a writable 32-bit global initialized to `-1`, meaning all CPU feature bits start enabled unless parsed CPU identifiers alter the mask. `yasm_x86__parse_insn` and `x86_new_jmp` read it to filter instruction forms. `yasm_x86__parse_cpu` mutates it with a mix of full assignments, bitwise ORs, and bit-clearing AND masks.

The `.rodata` section starts with many 28-byte instruction descriptor arrays. Labels include `not64_insn`, `onebyte_insn`, `twobyte_insn`, `threebyte_insn`, `onebytemem_insn`, `twobytemem_insn`, and many family-specific tables such as `mov_insn`, `arith_insn`, `call_insn`, `jmp_insn`, `jcc_insn`, floating point tables, MMX/SSE tables, 3DNow/Cyrix tables, and others. The generated code treats each descriptor as a fixed-width record stepped by `add ebx, 28`; fields are read at offsets such as `+0`, `+4`, `+8..+14`, and operand action words from `+16`.

`size_lookup.0` is an 8-byte operand-size lookup used by `x86_new_jmp`. `size_lookup.1` is a 32-bit lookup table used by `yasm_x86__parse_insn` to translate encoded operand-size bits into byte sizes. Several `.L...` jump tables implement generated lexer/parser state machines.

String constants include internal-error messages, user-facing diagnostics, and source location text `./modules/arch/x86/x86id.re`. Diagnostics visible in this chunk cover invalid operand conversions/types, invalid opcode/operand combinations, operand-size mismatch or omission, unknown operand actions, unknown CPU identifiers, and 64-bit-mode identifier warnings.

## APIs

Defined in this chunk:

- `x86_new_jmp` at line 6293: local helper that builds jump bytecode for branch-like instructions.
- `yasm_x86__parse_insn` at line 6569: exported instruction-form parser/bytecode builder.
- `yasm_x86__parse_cpu` at line 7506: exported CPU identifier parser that updates `cpu_enabled`.
- `yasm_x86__parse_check_id` at line 9127: exported identifier classifier/parser, but incomplete in this chunk.

External dependencies declared at lines 8-29:

- Error/reporting: `yasm_internal_error_`, `yasm__error`, `yasm__warning`.
- Expression/intnum: `yasm_expr_copy`, `yasm_expr_expr`, `yasm_expr_new`, `yasm_expr__contains`, `yasm_expr_int`, `yasm_expr_delete`, `yasm_intnum_new_uint`.
- Symbol/label: `yasm_symrec_define_label`.
- x86 architecture globals/helpers: `yasm_x86_LTX_mode_bits`, `yasm_x86__bc_new_jmp`, `yasm_x86__bc_new_insn`, `yasm_x86__get_reg_size`, `yasm_x86__ea_new_reg`, `yasm_x86__ea_set_disponly`, `yasm_x86__ea_new_imm`, `yasm_x86__set_rex_from_reg`.
- Effective-address helpers: `yasm_ea_get_disp`, `yasm_ea_delete`.
- Memory release: `yasm_xfree`.

## Control Flow

`x86_new_jmp` validates that the first operand has expression type `4`, creates or reuses a destination expression, defines a local `$` label with `yasm_symrec_define_label`, derives opcode bytes and operand/address size fields from the selected instruction descriptor, then scans candidate descriptor records to fill alternate short/near/far jump encodings. It respects 64-bit gating via descriptor bits and `yasm_x86_LTX_mode_bits`, and CPU gating via `cpu_enabled`. It finishes by calling `yasm_x86__bc_new_jmp` with a stack-built instruction/jump descriptor.

`yasm_x86__parse_insn` is a table-driven instruction matcher. It iterates through an instruction descriptor array, rejecting records whose mode bits, CPU feature mask, or operand count do not match. For each operand, a jump table keyed by low operand-type bits validates operand class and register/effective-address subtype, then size checks compare explicit operand size, inferred register size, and descriptor size bits through `size_lookup.1`. Target modifier validation follows through descriptor bits `0xE00`.

After a matching descriptor is found, `yasm_x86__parse_insn` either delegates jump construction to `x86_new_jmp` for branch descriptors or builds a normal instruction bytecode descriptor on the stack and calls `yasm_x86__bc_new_insn`. Operand action bits drive conversions: deleting consumed effective addresses or expressions, converting registers to EAs, marking displacement-only EAs, building immediates, setting ModRM/reg fields, setting REX bits in 64-bit mode, and attaching immediate expressions. Invalid user combinations call `yasm__error`; impossible generated-table cases call `yasm_internal_error_`.

`yasm_x86__parse_cpu` is a generated case-insensitive state machine over the CPU identifier string. It recognizes numeric x86 generations and named CPU/extension selectors such as AMD, Cyrix, MMX, SSE/SSE2, 3DNow, Athlon variants, and disable-style forms starting with `no...`. Successful paths mutate `cpu_enabled`; failed or trailing-character paths call `yasm__warning` with `LC12` and return. It does not allocate memory and returns through a simple epilogue.

`yasm_x86__parse_check_id` begins as another large generated state machine over an identifier string. It stores its first argument in `edi`, identifier pointer in `ecx`/`ebx`, and a third argument in `esi`. The visible body maps recognized identifiers to instruction descriptor table pointers and encoded IDs by writing through `edi` and `edi+4`, then jumps to common continuation labels. It also references 64-bit-mode warning strings and many descriptor table labels defined earlier in the chunk. This function continues past the chunk boundary.

## State

The only global mutable state visible here is `cpu_enabled`. Its value directly affects instruction availability in `x86_new_jmp` and `yasm_x86__parse_insn`, while `yasm_x86__parse_cpu` is the mutator.

The generated parser functions use stack-local bytecode descriptor buffers rather than named structs. Important state is held at negative `ebp` offsets: selected table pointer, encoded immediates, opcode bytes, REX/prefix bytes, operand counters, operand mismatch flags, and temporary expression/EA pointers. Because the source is generated assembly, these fields are implicit and should be treated as ABI-sensitive generated layout, not as hand-maintained local variables.

The current x86 mode is read from external byte `yasm_x86_LTX_mode_bits`; mode checks reject 64-bit-only or not-64-bit descriptors and adjust REX prefix handling.

## Risks

- This is generated assembly; manual edits risk desynchronizing it from the real generator/source (`x86id.c`/`x86id.re`) and from exact object-format test expectations.
- Control flow relies on many computed jump tables. A missing, moved, or misaligned table entry would silently redirect parsing to the wrong label.
- Descriptor records are fixed-width and accessed by numeric offsets. Any change to descriptor layout must update every generated access pattern.
- `cpu_enabled` is global process state. CPU parsing has side effects that influence later instruction parsing, so tests can be order-sensitive if state is not reset.
- The chunk ends mid-function. Any isolated analysis of `yasm_x86__parse_check_id` from this chunk is incomplete; its final return paths, common success/failure labels, and some warning/error behavior are outside the requested range.
- Diagnostics include literal strings containing `` `s' `` rather than a visible `%s`; this may be intentional generated test data or a conversion artifact and should be verified against the generator before changing.

## Unresolved Cross-Chunk References

- `yasm_x86__parse_check_id` continues after line 22727. Labels already referenced in this chunk but requiring later-line resolution include `.L7141`, later `.L9136` continuations, final `.L999` failure handling, epilogue labels, and additional identifier branches.
- Several descriptor tables defined before line 6275 are used extensively by `yasm_x86__parse_check_id`; later chunks likely finish the mapping from textual mnemonics/registers/prefixes to these table labels.
- The semantic definitions for descriptor bitfields and operand type/action constants are not present in this generated assembly. They must be reconciled with the source generator or related x86 parser headers when producing a per-file merged report.

# Research: sources/gcc/gcc/dwarf2asm.h

## Purpose

`dwarf2asm.h` is the narrow assembler-emission interface for GCC's DWARF support code. It declares helpers that lower already-computed DWARF concepts into target assembly output primitives: fixed-width integers, addresses, section-relative offsets, deltas, strings, and LEB128 encodings. The header does not contain policy or control logic itself; its role is to give producers such as `dwarf2cfi.cc` and `dwarf2out.cc` a stable way to serialize DWARF frame and debug records.

## Important APIs and Data Structures

- `dw2_assemble_integer(int, rtx)` emits an integer from an RTL expression, for cases where the value is represented as an `rtx` rather than a plain host integer.
- `dw2_asm_output_data_raw`, `dw2_asm_output_data` emit raw/fmt-annotated fixed-size integers.
- `dw2_asm_output_delta`, `dw2_asm_output_vms_delta` emit symbol differences, which are central for DWARF length and PC advance encoding.
- `dw2_asm_output_offset` overloads emit offsets against a symbol and section, with one overload carrying an extra constant bias.
- `dw2_asm_output_addr`, `dw2_asm_output_addr_rtx`, `dw2_asm_output_encoded_addr_rtx` emit plain or EH-encoded addresses.
- `dw2_asm_output_nstring` emits a bounded string payload.
- `dw2_asm_output_data_uleb128_raw`, `dw2_asm_output_data_uleb128`, `dw2_asm_output_data_sleb128_raw`, `dw2_asm_output_data_sleb128` cover DWARF variable-length integer encodings.
- `dw2_asm_output_symname_uleb128`, `dw2_asm_output_delta_uleb128` emit symbolic values through ULEB128 forms.
- `size_of_uleb128`, `size_of_sleb128`, `size_of_encoded_value`, `eh_data_format_name` support sizing and diagnostics before emission.
- `dw2_force_const_mem`, `dw2_output_indirect_constants` support materializing constants in memory so later DWARF emitters can reference them safely.

The header itself defines no structs; it relies on GCC core types such as `rtx`, `section`, `HOST_WIDE_INT`, and `unsigned HOST_WIDE_INT`.

## Control Flow

There is no executable control flow in this header. The observable pattern is layered:

1. DWARF producers compute semantic objects such as CFA rules, location expressions, encoded addresses, or section-relative references.
2. They choose one of the declared `dw2_asm_output_*` entry points that matches the representation required by the DWARF opcode or record field.
3. The implementation in the corresponding source file handles assembler syntax, target encoding details, and optional comment formatting.

This means call sites treat the header as the serialization boundary between DWARF construction and final textual/binary assembly output.

## Dependencies

- GCC RTL types: many APIs take `rtx`, so callers are expected to already be operating in GCC's RTL layer.
- GCC section abstractions: `dw2_asm_output_offset` uses `section *`.
- Host integer abstractions: `HOST_WIDE_INT` and `unsigned HOST_WIDE_INT`.
- GCC printf-attribute infrastructure: most formatted helpers use `ATTRIBUTE_NULL_PRINTF_n`.

The file is also implicitly coupled to whichever implementation unit defines these routines, and to assembler/back-end conventions used by DWARF emission code.

## Integration Points

- `sources/gcc/gcc/dwarf2cfi.cc` uses these declarations to emit call frame instructions and complex CFA expressions.
- DWARF debug info producers elsewhere in GCC use the same interface for `.debug_*`, `.eh_frame`, and `.debug_frame` payloads.
- EH-specific code depends on `dw2_asm_output_encoded_addr_rtx` and `eh_data_format_name` to respect target EH pointer encodings.
- Constant-pool related DWARF emission can route through `dw2_force_const_mem` and `dw2_output_indirect_constants`.

## Risks

- The interface is low-level and weakly typed: width, encoding kind, and section semantics are selected by callers, so mistakes at call sites can silently produce malformed DWARF.
- The overloaded `dw2_asm_output_offset` forms make constant-bias vs no-bias calls easy to confuse during maintenance.
- `rtx`-based APIs inherit RTL complexity; invalid modes or non-constant expressions can surface late in emission.
- EH encodings are target-sensitive, so misuse of `dw2_asm_output_encoded_addr_rtx` can break unwinding rather than ordinary debug info.

## Test/Build Signals

- This header is included successfully by DWARF producers such as `dwarf2cfi.cc`; compile-time health is therefore the primary direct signal.
- The declared `ATTRIBUTE_NULL_PRINTF_n` annotations provide build-time format checking for annotated comment strings.
- Runtime validation is indirect: successful assembly and correct `.debug_frame`/`.eh_frame` generation depend on the implementations matching these declarations and on consumers like `output_cfi` selecting the correct helper.

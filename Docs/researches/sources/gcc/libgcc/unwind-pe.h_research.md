# Research: sources/gcc/libgcc/unwind-pe.h

## Purpose
This header implements the low-level decoding helpers for DWARF pointer encodings and LEB128 values. It is a shared utility layer used by LSDA parsing, FDE decoding, and `.eh_frame_hdr` lookup.

## Important APIs/Data Structures
- Defines DWARF pointer-encoding constants such as `DW_EH_PE_absptr`, `DW_EH_PE_pcrel`, `DW_EH_PE_datarel`, `DW_EH_PE_indirect`, and `DW_EH_PE_omit`.
- Utility functions: `size_of_encoded_value`, `base_of_encoded_value`, `read_uleb128`, `read_sleb128`, `read_encoded_value_with_base`, and `read_encoded_value`.
- Optionally depends on `_Unwind_gnu_Find_got` for targets that need GOT-based relocations.

## Control Flow
- `size_of_encoded_value` maps the low nibble of an encoding to a byte width.
- `base_of_encoded_value` selects the appropriate relative base from an unwind context.
- `read_uleb128` and `read_sleb128` decode variable-length integers.
- `read_encoded_value_with_base` performs the full decode pipeline: consume bytes according to format, apply the appropriate base, and optionally follow an indirect pointer.
- `read_encoded_value` is a context-based convenience wrapper.

## Dependencies
- Requires `_Unwind_Context` accessors from the unwind implementation.
- Includes target-conditioned abort helpers and may use C++ `std::abort` in C++ mode.

## Integration Points
- Used by `unwind-c.c`, `unwind-dw2.c`, `unwind-dw2-fde.c`, and `unwind-dw2-fde-dip.c`.
- It is the common decoder for LSDA addresses, FDE initial locations, ranges, personality pointers, and frame-header tables.

## Risks
- A wrong base or indirect-handling choice changes every higher-level unwind consumer.
- The header supports many encoding combinations, but some callers intentionally disable parts via `NO_SIZE_OF_ENCODED_VALUE` or `NO_BASE_OF_ENCODED_VALUE`, so include-order and macro configuration matter.

## Test/Build Signals
- Validation comes from all consumers that parse LSDA/FDE/EH-frame-header data.
- Good targeted tests cover absolute, PC-relative, data-relative, aligned, indirect, and LEB128-encoded forms.

# Research: sources/gcc/gcc/dwarf2out.h

## Purpose

`dwarf2out.h` is the public type-and-function contract for GCC's DWARF emission implementation, primarily the logic implemented in `dwarf2out.cc` and `dwarf2cfi.cc`. The header exposes the internal graph of DWARF entities that other GCC debug-generation code needs to construct, inspect, and emit debug information and call frame information.

The file is not a generic user-facing API. It is a compiler-internal boundary that standardizes how DWARF DIEs, location expressions, call frame instructions, and attribute values are represented in memory so multiple DWARF-related translation units can cooperate.

## Important APIs/Data Structures

### Reference typedefs

The header establishes pointer aliases such as `dw_die_ref`, `dw_val_ref`, `dw_cfi_ref`, `dw_loc_descr_ref`, `dw_loc_list_ref`, and `dw_discr_list_ref`. These aliases make the rest of GCC treat DWARF nodes as opaque handles while still sharing concrete structures internally.

### Call frame information

- `enum dw_cfi_oprnd_type` classifies the operand encoding expected for each CFI opcode.
- `union dw_cfi_oprnd` stores one typed operand for a CFI instruction.
- `struct dw_cfi_node` pairs a `dwarf_call_frame_info` opcode with two tagged operands.
- `typedef vec<dw_cfi_ref, va_gc> *cfi_vec` is the GC-managed vector used to hold CFI sequences.
- `struct dw_fde_node` models a Frame Description Entry, including begin/end labels, per-function CFI, stack realignment state, section-switch tracking, and exception/debug-related flags.

These types are the core contract between DWARF frame construction and later emission.

### CFA representation

- `struct cfa_reg` represents a DWARF frame register, including multi-register spans for targets such as AMDGCN.
- `struct dw_cfa_location` abstracts CFA computation as either direct `REG + OFFSET` or indirect `*(REG + BASE_OFFSET) + OFFSET`.

This is important because the file no longer assumes a simple fixed CFA representation; consumers must preserve the richer form.

### Attribute and location value model

- `enum dw_val_class` enumerates all supported DWARF value encodings, including constants, addresses, DIE references, location lists, discriminants, files, strings, and symbolic views.
- `struct dw_val_node` is the central tagged union used both for DIE attributes and location-expression operands.
- `struct dw_loc_descr_node` is a chained DWARF stack-machine instruction sequence built from two `dw_val_node` operands plus opcode metadata.
- `struct dw_loc_list_struct` represents range-based variable location lists, including address table entries, section relativity, view numbers, emission state, replacement state, and hashing metadata.

This cluster is the most important general-purpose data model in the header: attributes, expressions, and loclists all pass through it.

### Discriminants and wide integers

- `struct dw_discr_value` and `struct dw_discr_list_node` model variant-part discriminant matching, including ranges.
- `struct dw_wide_int` stores variable-sized integers with precision/length accessors and comparison helpers built on `wide_int_ref`.

These types support language-specific debug metadata that cannot be represented as simple host integers.

### Language-facing metadata helpers

- `struct array_descr_info` describes multidimensional array metadata, bounds, strides, rank, and ordering.
- `struct fixed_point_type_info` describes fixed-point scale factors in binary, decimal, or arbitrary rational form.
- `struct dwarf_file_data` stores source-file keys, filenames, and emitted numbering.

### Exported functions

The header exports several groups of functions:

- CFA/location builders: `build_cfa_loc`, `build_cfa_aligned_loc`, `build_span_loc`, `mem_loc_descriptor`.
- Comparison/output helpers: `loc_descr_equal_p`, `size_of_locs`, `output_loc_sequence`, `output_loc_sequence_raw`, `output_cfi`, `output_cfi_directive`, `dwarf2out_emit_cfi`.
- Cross-file coordination: `lookup_cfa_1`, `cfa_equal_p`, `dwarf2out_alloc_current_fde`, `dwarf2cfi_cc_finalize`, `dwarf2out_cc_finalize`.
- Debug/introspection helpers: `debug_dwarf`, `debug_dwarf_die`, `debug_dwarf_loc_descr`, `debug(die_struct&)`, `debug(die_struct*)`.
- DIE/attribute accessors: `get_AT`, `AT_int`, `AT_unsigned`, `AT_loc`, `get_AT_ref`, `get_AT_string`, `AT_class`, `get_AT_unsigned`, `get_AT_flag`, `add_name_attribute`, `new_die_raw`, `base_type_die`, `lookup_decl_die`, `lookup_type_die`, `dw_get_die_child`, `dw_get_die_sib`, `dw_get_die_parent`, `dw_get_die_tag`, `get_AT_file`.

## Control Flow

As a header, `dwarf2out.h` does not implement execution flow directly, but it defines the dataflow shape used by the DWARF pipeline:

1. Frontend or middle-end debug producers build DIE trees and attribute nodes using `dw_die_ref`, `dw_attr_node`, and `dw_val_node`.
2. Location producers construct expression chains and location lists using `dw_loc_descr_node` and `dw_loc_list_struct`.
3. Frame-related code creates `dw_cfi_node` sequences and attaches them to `dw_fde_node` records, typically through the shared `cie_cfi_vec` and current FDE allocation helper.
4. Emission code serializes those structures via `output_loc_sequence`, `output_cfi`, and related helpers.
5. Finalization hooks flush or close DWARF state at compilation-unit end.

The control-flow significance of the header is therefore architectural rather than algorithmic: it codifies the handoff points between DWARF construction, canonicalization, and emission.

## Dependencies

The header has a direct include dependency on `dwarf2.h`, and its declarations visibly depend on many GCC core types that must already be available to includers:

- `tree`
- `rtx`
- `machine_mode`
- `poly_int64`
- `HOST_WIDE_INT`
- `double_int`
- `hashval_t`
- GCC GC annotations such as `GTY`
- GCC vector templates such as `vec<...>`

It also depends semantically on DWARF enums like `dwarf_call_frame_info`, `dwarf_attribute`, `dwarf_location_atom`, and `dwarf_tag`.

The file is therefore tightly coupled to GCC's internal type universe and cannot stand alone.

## Integration Points

- `dwarf2out.cc` and `dwarf2cfi.cc` are the explicit primary integration points; the header comments split the interface in both directions.
- Other DWARF-based debug formats can use exposed internals like `dw_attr_node`, DIE accessors, and `dwarf_file_data`.
- Call-frame generation integrates through `cie_cfi_vec`, `dw_fde_node`, `lookup_cfa_1`, and `output_cfi`.
- Variable-tracking and location emission integrate through `mem_loc_descriptor`, `dw_loc_descr_node`, and `dw_loc_list_struct`.
- Language-specific debug generation integrates through array and fixed-point descriptor structs.

This makes the header both a shared ABI for GCC's DWARF implementation and a concentration point for internal coupling.

## Risks

- The heavy use of tagged unions and `GTY` descriptors means structural mismatches can become GC or serialization bugs rather than simple type errors.
- `dw_val_node` multiplexes several roles: attribute value, location operand, and some metadata storage. That saves space but increases the chance of misuse.
- `dw_cfa_location` and `cfa_reg` encode architecture-specific subtleties such as indirect CFA computation and multi-register spans; incomplete target support could quietly misdescribe unwind state.
- `dw_loc_list_struct` carries many state bits (`resolved_addr`, `replaced`, `emitted`, `num_assigned`, `offset_emitted`, `noted_variable_value`, `force`), which suggests risk of lifecycle bugs if producers and emitters disagree about ownership or emission phase.
- The extern-heavy interface exposes internal representation broadly, making refactors expensive and increasing the risk of hidden invariants across translation units.

## Test/Build Signals

- The header guard `GCC_DWARF2OUT_H` is standard build hygiene.
- `GTY` annotations throughout the node structures indicate these types participate in GCC's garbage-collected memory model; successful builds depend on generator compatibility.
- Inline helpers on `dw_wide_int` and `cfa_reg` encode invariants that can be compiled and type-checked without needing separate definitions.
- The split comments `Interface from dwarf2out.cc to dwarf2cfi.cc` and vice versa are a strong build signal that cross-translation-unit consistency matters here.
- There are no explicit tests in the file, but the presence of debug helpers like `debug_dwarf_die` and `debug_dwarf_loc_descr` suggests internal diagnostics are expected during DWARF development.

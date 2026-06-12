# Research: sources/gcc/gcc/fortran/iso-c-binding.def

## Purpose

`iso-c-binding.def` is the declarative source of truth for entities exported by the intrinsic `ISO_C_BINDING` module. It lists named integer, unsigned, real, complex, logical, character-kind, character-constant, derived-type, function, and subroutine entries together with the minimum standard level that enables each one.

## Important APIs and Data Structures

- Macro extension points:
  - `NAMED_INTCST`
  - `NAMED_UINTCST`
  - `NAMED_REALCST`
  - `NAMED_CMPXCST`
  - `NAMED_LOGCST`
  - `NAMED_CHARKNDCST`
  - `NAMED_CHARCST`
  - `DERIVED_TYPE`
  - `NAMED_FUNCTION`
  - `NAMED_SUBROUTINE`
- The file is structured as an ordered table. The comment explicitly says entry order matters for `.mod` backward compatibility.
- Named entities include:
  - scalar kind constants such as `c_int`, `c_long`, `c_float`, `c_double_complex`
  - GNU extensions such as `c_int128_t`, `c_float128`, and related complex/least/fast variants
  - character constants such as `c_null_char`, `c_new_line`, `c_horizontal_tab`
  - derived types `c_ptr`, `c_funptr`, `c_null_ptr`, `c_null_funptr`
  - procedures like `c_f_pointer`, `c_associated`, `c_loc`, `c_sizeof`, `f_c_string`

## Control Flow

There is no runtime control flow here. The operational flow is inclusion-based:

- A consumer defines the relevant `NAMED_*` macros.
- Including this file expands the ordered list into concrete module-building code, metadata tables, or trans-type mappings.
- Unsupported macro hooks default to empty definitions so consumers can select only the categories they need.

The values themselves are partly computed expressions, not just literals. Examples include:

- `get_int_kind_from_node(...)`
- `get_int_kind_from_name(...)`
- `get_real_kind_from_node(...)`
- `get_int_kind_from_width(...)`
- `lang_hooks.to_target_charset(...)`

That means consumers evaluate target-dependent queries while expanding the table.

## Dependencies

- Depends on a preexisting macro environment supplying the `NAMED_*` and `DERIVED_TYPE` hooks.
- Depends on frontend/global target information such as:
  - GCC type nodes (`short_integer_type_node`, `long_double_type_node`, `ptr_type_node`, `float128_type_node`)
  - helper queries like `get_int_kind_from_name` and `get_unsigned_kind_from_node`
  - standard flags such as `GFC_STD_F2003`, `GFC_STD_F2018`, `GFC_STD_GNU`, `GFC_STD_UNSIGNED`
  - `lang_hooks.to_target_charset` for target character encoding
- The file header notes that ordering is part of `.mod` backward compatibility, so module serialization format depends on this exact sequence.

## Integration Points

- This file is the module-definition contract for `ISO_C_BINDING`. Front-end module construction and any code that maps module symbols to target properties depend on it.
- The comments specifically mention use in `trans-types.cc`, showing that the same table feeds both symbol exposure and lowering/type-translation decisions.
- Function and subroutine entries tie module-visible names such as `c_loc` and `c_f_pointer` to internal intrinsic IDs like `GFC_ISYM_C_LOC` and `GFC_ISYM_C_F_POINTER`.
- Target-dependent kind discovery integrates host compiler type information into Fortran module contents, which is exactly what `ISO_C_BINDING` is supposed to expose.

## Risks

- Order sensitivity is the primary risk. Reordering entries can break `.mod` compatibility even if symbol contents stay the same.
- Target-dependent expressions can yield unsupported or sentinel values, as shown by the `float128_type_node == NULL_TREE ? -4 : ...` pattern. Consumers must interpret such values correctly.
- GNU extension entries are interleaved with standard entries. Maintenance mistakes can accidentally shift standard gating or expose symbols under the wrong mode.
- Because the file is declarative and macro-driven, many errors will appear only in the generated consumer code, not locally in this file.

## Test and Build Signals

- The explicit backward-compatibility comment implies module file compatibility tests are important when this table changes.
- Target-dependent kind expressions suggest coverage should include multiple targets or configuration matrices, especially for `_Float128`, pointer-size-dependent kinds, and unsigned extensions.
- Successful generation/use of the `ISO_C_BINDING` intrinsic module is the practical build signal that consumer macro expansions remain consistent.
- There is no standalone executable logic here; validation is through module-generation and intrinsic-module semantic tests.
- I did not run a local build or tests for this report.

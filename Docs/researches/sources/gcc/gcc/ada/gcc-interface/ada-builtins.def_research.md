# Research: sources/gcc/gcc/ada/gcc-interface/ada-builtins.def

## Purpose
Enumerates GNAT-specific builtin functions and binds each one to a symbolic type signature and GCC attribute list through the `DEF_ADA_BUILTIN` macro interface.

## Important APIs/Data Structures
- `BUILT_IN_EXPECT` with `"expect"` and `BT_FN_BOOL_BOOL_BOOL`
- `BUILT_IN_LIKELY` with `"likely"` and `BT_FN_BOOL_BOOL`
- `BUILT_IN_UNLIKELY` with `"unlikely"` and `BT_FN_BOOL_BOOL`
- `BUILT_IN_RETURN_SLOT` with `"return_slot"` and `BT_FN_PTR_SSIZE`
- All use `ATTR_CONST_NOTHROW_LEAF_LIST`.

## Control Flow
- Inclusion-time data expansion only: the consumer defines `DEF_ADA_BUILTIN(ENUM, NAME, TYPE, ATTRS)` and this file instantiates one entry per GNAT builtin.
- The ordering and enum names become part of builtin registration and lookup in the GCC interface.

## Dependencies
- `ada-builtin-types.def` for the referenced `BT_FN_*` signatures.
- GCC builtin attribute lists and registration machinery.

## Integration Points
- Supplies the Ada-specific builtin catalog used by the GNAT GCC interface.
- Works with `ada-tree.h`, which remaps some builtin enum names onto coroutine builtin slots to define them locally.

## Risks
- Misdeclared attributes can alter optimization, exception, or purity assumptions.
- Name/type mismatches will surface as wrong-code or failed builtin resolution rather than obvious parser errors.

## Test/Build Signals
- Build signal is successful inclusion into builtin registration code.
- Real validation comes from compiler tests using Ada intrinsics such as branch prediction helpers and return-slot introspection.

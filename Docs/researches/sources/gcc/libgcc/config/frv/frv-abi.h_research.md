# Research: sources/gcc/libgcc/config/frv/frv-abi.h

## Purpose
This header remaps generic `libgcc` helper names onto FR-V ABI-mandated symbol names and provides helper stubs for some renamed doubleword shift operations.

## Important APIs/Data Structures
- Key macros are `RENAME_LIBRARY`, `CREATE_DOUBLE_SHIFT`, and many `DECLARE_LIBRARY_RENAMES` definitions selected by build context.
- Remaps generic helpers such as `__extendsfdf2`, `__fixdfsi`, `__adddi3`, `__divdi3`, and others onto FR-V ABI spellings like `__ftod`, `__dtoi`, `__addll`, and `__divll`.

## Control Flow
- No runtime control flow in this header itself; it injects assembly symbol aliases and tiny wrapper stubs at compile time.

## Dependencies
- Depends on assembler syntax differences for underscored vs non-underscored symbol environments.
- Intended for inclusion by libgcc build machinery selecting one rename set at a time.

## Integration Points
- Bridges GCC's generic helper naming to the FR-V external ABI.
- Closely related to the entry points implemented in `frv/lib1funcs.S` and the trivial C wrappers in this directory.

## Risks
- Because `DECLARE_LIBRARY_RENAMES` is repeatedly redefined, the surrounding build context must include it in the intended single-purpose way.
- Wrong renames create ABI-visible link failures or, worse, silent symbol mismatches.

## Test/Build Signals
- Link-time resolution of expected FR-V ABI names is the main signal.
- ABI compatibility tests against external FR-V code are especially relevant.

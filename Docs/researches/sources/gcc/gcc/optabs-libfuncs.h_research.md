# Research: sources/gcc/gcc/optabs-libfuncs.h

## Purpose
Declares the public interface for querying, generating, and initializing optab-to-libcall mappings.

## Important APIs/data structures
- Lookup: `convert_optab_libfunc`, `optab_libfunc`.
- Generator families: `gen_int_libfunc`, `gen_fp_libfunc`, `gen_fixed_libfunc`, conversion-specific `gen_*_conv_libfunc`, and mixed-mode helpers.
- Libfunc decl/symbol helpers: `build_libfunc_function_visibility`, `build_libfunc_function`, `init_one_libfunc_visibility`, `init_one_libfunc`, `set_user_assembler_libfunc`.
- Registration/init: `set_optab_libfunc`, `set_conv_libfunc`, `init_optabs`, `init_sync_libfuncs`.

## Control flow
The header contains declarations only. It exposes both high-level initialization entry points and low-level helpers used by target code or generated optab tables to install libcalls.

## Dependencies
- Includes `insn-opinit.h` for optab and convert-optab types.
- Requires RTL/tree types at include sites for return values like `rtx` and `tree`.

## Integration points
Serves as the API boundary between generic optab expanders, target-specific libfunc initialization, and the implementation in `optabs-libfuncs.cc`. Consumers use it either to query fallback availability or to customize libcall naming.

## Risks
- Large surface area means signature drift would break many middle-end callers.
- Because declarations expose both initialization and mutation functions, misuse can perturb global target state.

## Test/build signals
Compile/link success across many middle-end files is the immediate signal. Runtime correctness is verified indirectly when optab expansion falls back to correctly named runtime helpers.

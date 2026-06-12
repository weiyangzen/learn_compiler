# Research: sources/gcc/gcc/optabs-libfuncs.cc

## Purpose
Maintains the mapping from GCC optabs to fallback library calls. It lazily creates libfunc names and declarations, stores them in per-target hash tables, and initializes standard runtime helper names for arithmetic, conversion, and atomic synchronization operations.

## Important APIs/data structures
- Query functions: `convert_optab_libfunc`, `optab_libfunc`.
- Registration functions: `set_optab_libfunc`, `set_conv_libfunc`, `init_optabs`, `init_sync_libfuncs`.
- Name generators: `gen_libfunc` and the many typed wrappers such as `gen_int_libfunc`, `gen_fp_libfunc`, `gen_trunc_conv_libfunc`, `gen_extend_conv_libfunc`.
- `target_libfuncs`, `libfunc_hash`, `libfunc_entry`, and `libfunc_decls` hash tables.
- Decl builders: `build_libfunc_function_visibility`, `init_one_libfunc_visibility`, `set_user_assembler_libfunc`.

## Control flow
Lookup functions first probe the relevant optab/libfunc hash entry. If absent, they consult generated definition tables (`normlib_def` / `convlib_def`) and invoke the stored generator callback to synthesize and register the libcall name on demand. `init_optabs` resets the hash, asks `init_all_optabs` for machine instruction handlers, installs standard fallback libcalls like `ffs`, `bswap`, `cabs`, and unwind helpers, then lets the target override or extend libcalls.

The generator helpers encode naming conventions based on mode class, signedness, decimal-float prefix, GNU prefix policy, and widening/truncation semantics.

## Dependencies
- Optab metadata from `insn-opinit.h` and generated `*_def` tables.
- Target hooks and mode utilities.
- RTL/tree/varasm infrastructure to create `FUNCTION_DECL`s and `SYMBOL_REF`s.
- `optabs-query.h` for some capability helpers.

## Integration points
This file is the fallback path when `optabs-query` determines no direct instruction is available. Many expanders rely on these mappings to decide whether an operation can still be implemented through libgcc/libc helpers.

## Risks
- Name-generation logic is convention-heavy and target-sensitive; subtle mistakes break ABI/runtime linkage rather than compilation.
- Hash tables are global/per-target state and must stay synchronized with target switching.
- Comments note historical uncertainty around direct-vs-libcall optab classification, so some call sites may query ranges imperfectly.

## Test/build signals
Compilation pulls in generated GC metadata (`gt-optabs-libfuncs.h`). Build/bootstrap and runtime library-link success are the main signals. There are no local selftests; failures typically surface as unresolved symbols, wrong helper names, or missed fallback expansion.

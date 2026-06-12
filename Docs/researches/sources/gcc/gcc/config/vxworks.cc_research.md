# Research: sources/gcc/gcc/config/vxworks.cc

## Purpose
This source file implements VxWorks target runtime hooks that are awkward or impossible to express in specs alone. It mainly handles constructor/destructor section emission, emulated TLS setup for older VxWorks variants, option override behavior, and cache-flush builtin expansion.

## Important APIs/data structures
- `vxworks_asm_out_constructor` / `vxworks_asm_out_destructor`: force prioritized `.ctors`/`.dtors` section usage when init/fini arrays are unavailable.
- `vxworks_emutls_var_fields` and `vxworks_emutls_var_init`: build the emulated TLS control-object layout and initializer.
- `vxworks_override_options()`: updates `targetm.have_tls`, `targetm.emutls.*`, ctor/dtor support, PIC legality, and DWARF strictness.
- `vxworks_emit_call_builtin___clear_cache(...)`: lowers cache clearing to `cacheTextUpdate`.

## Control flow
When init/fini arrays are disabled, constructor and destructor hooks always choose numbered priority sections to preserve VxWorks runtime expectations around sentinels. During option override, the file first decides whether native TLS exists; if not, it populates the emutls hook set and section names. It then enables ctor/dtor support based on target mode, rejects PIC for non-RTP targets, and defaults `dwarf_strict` for VxWorks debuggers. The clear-cache helper computes `end - begin` and emits a library call to `cacheTextUpdate`.

## Dependencies
The file relies heavily on GCC middle-end target hooks and tree/RTL constructors such as `build_decl`, `build_constructor`, `emit_library_call`, `fold_convert`, and `get_cdtor_priority_section`. It also depends on policy macros from `vxworks.h`, including `VXWORKS_HAVE_TLS`, `TARGET_VXWORKS_RTP`, and `TARGET_VXWORKS_HAVE_CTORS_DTORS`.

## Integration points
`vxworks.h` exposes these routines through target hook macros like `VXWORKS_OVERRIDE_OPTIONS`, `TARGET_ASM_CONSTRUCTOR`, `TARGET_ASM_DESTRUCTOR`, and `TARGET_EMIT_CALL_BUILTIN___CLEAR_CACHE`. The emutls layout feeds GCC’s generic emutls lowering, while constructor section choices affect linker/runtime startup behavior.

## Risks
The TLS control object layout is ABI-sensitive: field order, types, or initializer semantics cannot drift without breaking runtime lookup. The ctor/dtor path also depends on VxWorks linker/runtime conventions that are not self-validating inside GCC. The cache flush lowering assumes `cacheTextUpdate(void *, size_t)` is the correct low-level primitive for affected systems.

## Test/build signals
Relevant signals include TLS execution tests on VxWorks 6 versus 7, constructor priority tests, and compile-only diagnostics for illegal PIC-on-kernel invocations. Build-time evidence includes successful hook registration and no tree/RTL API mismatches.

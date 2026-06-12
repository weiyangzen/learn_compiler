# Research: sources/gcc/gcc/debug.h

## Purpose
`debug.h` defines GCC's abstract debug-output hook interface. It describes every callback the middle end may invoke while generating debug information and publishes global hook instances for supported backends and the no-op implementation.

## Important APIs/data structures
- `struct gcc_debug_hooks`: large callback table covering lifecycle, source mapping, blocks, functions, declarations, DIE references, labels, var locations, PCH, text-section switches, and naming.
- `extern const struct gcc_debug_hooks *debug_hooks`: active backend-selected hook table.
- Declarations for do-nothing helpers and concrete hook tables (`do_nothing_debug_hooks`, `dwarf2_debug_hooks`, `xcoff_debug_hooks`, etc.).
- Dwarf-related helpers such as `dwarf2out_begin_prologue`, `dwarf2out_end_epilogue`, and format capability predicates.
- `decl_to_instance_map_t` and `maybe_create_decl_to_instance_map`: support for final-scan instance discriminator tracking.

## Control flow
This header defines the dispatch contract rather than the implementation. Compiler subsystems call through `debug_hooks->...` at specific points in compilation. Backend selection in the wider compiler initializes `debug_hooks` to one of the exported tables. The header also provides the inline helper `maybe_create_decl_to_instance_map`, which lazily allocates the global `decl_to_instance_map` if absent.

The comments are operationally important: they describe when each hook fires, what information is available at that point, and where early-vs-late debug emission boundaries lie.

## Dependencies
- Uses GCC IR types `tree`, `const_tree`, `rtx_insn`, `rtx_code_label`, and `hash_map`.
- Tied to final-scan and DWARF infrastructure elsewhere in GCC.

## Integration points
- Central abstraction point for all debug formats used by the GCC middle and back ends.
- Front ends register translation units and built-in types through these hooks.
- Late RTL/final emission paths use label, var-location, prologue/epilogue, and line hooks.
- `dump_go_spec_init` extends the mechanism for `-fdump-go-spec`.

## Risks
- The struct is effectively ABI-like inside GCC: adding or reordering hooks requires synchronized updates to all hook table initializers.
- The file explicitly warns against adding new non-DWARF target formats, so architectural decisions are encoded in comments as well as APIs.
- Null or inconsistent `debug_hooks` selection would break broad swaths of compilation.

## Test/build signals
- Compile-time initializer checking catches many interface drifts.
- Runtime correctness is exercised indirectly by every debug-format regression suite.
- The inline allocator helper is simple and guarded by a null check, with no dedicated local tests.

# Research: sources/gcc/gcc/tree-emutls.cc

## Purpose
This file lowers thread-local storage references into GCC’s emulated TLS runtime when the target lacks native TLS support. It creates per-variable control objects, rewrites GIMPLE uses of TLS variables into calls to `__emutls_get_address`, updates varpool/cgraph state for LTO-safe symbol handling, and registers a simple IPA pass that runs the transformation before serialization.

## Important APIs/Data Structures
- `tls_var_data`
  - `varpool_node *control_var`
  - `tree access`
- `tls_map : hash_map<varpool_node *, tls_var_data> *` maps each TLS variable to its control variable and a cached per-block SSA address value.
- `emutls_object_type` caches the `struct __emutls_object` tree type.
- Naming/type/init helpers:
  - `prefix_name`
  - `get_emutls_object_name`
  - `default_emutls_var_fields`
  - `default_emutls_var_init`
  - `get_emutls_object_type`
  - `get_emutls_init_templ_addr`
  - `new_emutls_decl`
- Lowering helpers:
  - `gen_emutls_addr`
  - `lower_emutls_1`
  - `lower_emutls_stmt`
  - `lower_emutls_phi_arg`
  - `lower_emutls_function_body`
- Pass entry point:
  - `ipa_lower_emutls`
  - `make_pass_ipa_lower_emutls`

## Control Flow
- `pass_ipa_lower_emutls::gate` runs only when `targetm.have_tls` is false and no prior hard errors were seen.
- `ipa_lower_emutls` scans the global variable pool for TLS variables, collects aliases, and exits early if none exist.
- It allocates `tls_map`, creates control variables for each TLS variable via `create_emultls_var`/`new_emutls_decl`, and adjusts alias metadata where needed.
- For COMMON TLS variables that cannot be fully statically initialized, `emutls_common_1` appends constructor statements that call `BUILT_IN_EMUTLS_REGISTER_COMMON`.
- The pass then walks each already-lowered function body with `lower_emutls_function_body`:
  - clear cached `access` SSA names per edge or basic block
  - rewrite PHI arguments first
  - rewrite statements by walking operands
  - replace `var` with `*addr` or `&var` with `addr`
  - materialize `addr` through a `BUILT_IN_EMUTLS_GET_ADDRESS` call inserted close to first use
- If edge insertions were required for PHIs, it commits them after block traversal.
- Finally, it emits a static constructor if COMMON-variable registration code was accumulated and then deletes `tls_map`.

## Dependencies
- Tree/GIMPLE/SSA infrastructure: `tree.h`, `gimple.h`, `ssa.h`, `gimple-walk.h`, `gimple-iterator.h`, `gimplify.h`.
- Callgraph/varpool and IPA: `cgraph.h`.
- Object layout and assembler details: `stor-layout.h`, `varasm.h`, `backend.h`, `target.h`.
- Constant folding and language hooks: `fold-const.h`, `langhooks.h`.
- Pass framework: `tree-pass.h`.
- Diagnostics core only for `seen_error()`.

## Integration Points
- Uses target hooks under `targetm.emutls.*` so targets can override naming, object layout, section placement, and initialization.
- Inserts callgraph edges and IPA references for the runtime builtin and new control variables, keeping LTO/whole-program analysis consistent.
- Replaces original TLS variable symbol exposure by assigning a `DECL_VALUE_EXPR` that points at the control variable, which downstream debug/DWARF code recognizes specially.

## Risks
- Correctness depends on running early enough that symbol-table rewrites happen before LTO materialization, but late enough that function bodies are lowered and walkable.
- The operand rewriter has special handling for address expressions and debug statements; mistakes here can create invalid GIMPLE or broken debug info.
- Alias handling is nontrivial: TLS aliases and alias-pair rewriting must stay synchronized with newly created control objects.
- Cached `access` SSA names are intentionally reused only within one block or edge processing window; broader reuse would silently extend lifetimes or cross dominance boundaries incorrectly.

## Test/Build Signals
- Build signal: this file defines the `emutls` simple IPA pass and target hook defaults, so targets without native TLS depend on it for successful middle-end lowering.
- Runtime signal: on non-native-TLS targets, generated IR should contain `__emutls_get_address` and optional `__emutls_register_common` calls rather than direct TLS variable accesses.
- Regression signal: tests for TLS globals, aliases, COMMON TLS objects, debug info, and LTO on `!targetm.have_tls` configurations are the natural validation surface.

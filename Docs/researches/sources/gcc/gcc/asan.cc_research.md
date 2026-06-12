# Research: sources/gcc/gcc/asan.cc

## Purpose

`asan.cc` is GCC's sanitizer instrumentation implementation for AddressSanitizer plus the related HWAddressSanitizer and memory-tagging paths. It lowers GIMPLE and RTL/compiler-expansion events into runtime checks, stack/global poisoning logic, sanitizer builtin declarations, and translation-unit constructors/destructors that register globals and initialize the runtime.

## Important APIs and data structures

- Global sanitizer state:
  - `asan_shadow_offset_value`, `asan_shadow_offset_computed`: cache the shadow offset chosen by target hooks or command-line override.
  - `sanitized_sections`: user-provided section glob patterns for selective global sanitization.
  - `asan_handled_variables`, `asan_used_labels`: transient per-function sets used by use-after-scope and stack handling.
  - `asan_shadow_set`: distinct alias set for shadow-memory accesses.
  - `shadow_ptr_types[3]`: cached pointer types to 1-, 2-, and 4-byte shadow accesses.
- HWASAN stack state:
  - `hwasan_stack_var`: records untagged/tagged bases, byte range, and per-object tag offset.
  - `hwasan_tagged_stack_vars`: collected stack objects later emitted in `hwasan_emit_prologue`.
  - `hwasan_frame_base_ptr`, `hwasan_frame_base_init_seq`, `hwasan_frame_tag_offset`: deferred frame-base/tag bookkeeping.
- Memory-reference deduplication:
  - `asan_mem_ref`, `asan_mem_ref_hasher`, `asan_mem_ref_ht`: track already-instrumented accesses inside extended basic blocks.
- Public entry points declared in `asan.h`:
  - `asan_function_start`, `asan_finish_file`, `asan_emit_stack_protection`, `asan_emit_allocas_unpoison`, `asan_protect_global`.
  - `asan_expand_check_ifn`, `asan_expand_mark_ifn`, `asan_expand_poison_ifn`.
  - `hwasan_*`, `gate_hwasan`, `gate_memtag`, `create_cond_insert_point`.
- Pass objects:
  - `pass_asan` and `pass_asan_O0` run the GIMPLE instrumentation pass.

## Control flow

- Option and target setup:
  - `set_asan_shadow_offset` parses a user override.
  - `asan_shadow_offset` lazily queries `targetm.asan_shadow_offset()`.
  - `asan_maybe_insert_dynamic_shadow_at_function_entry` materializes a local copy of `__asan_shadow_memory_dynamic_address` when the target uses a dynamic shadow base.
- Per-function instrumentation:
  - `asan_instrument` is the pass body. It initializes sanitizer builtins, chooses ASan versus HWASAN/MTE behavior, and calls `transform_statements`.
  - `transform_statements` walks each basic block, flushing the dedup table on extended-basic-block boundaries and dispatching to `maybe_instrument_assignment` or `maybe_instrument_call`.
  - These helpers ultimately call `instrument_derefs`, `instrument_mem_region_access`, and `build_check_stmt` to insert internal-function checks (`IFN_ASAN_CHECK` or `IFN_HWASAN_CHECK`) before loads/stores or memory intrinsics.
- Internal-function expansion:
  - `asan_expand_check_ifn` lowers `IFN_ASAN_CHECK` either to direct shadow-memory tests plus report calls, or to callback-style runtime helpers when requested.
  - `hwasan_expand_check_ifn` lowers `IFN_HWASAN_CHECK` into `__hwasan_load*` / `__hwasan_store*` builtins, guarding zero-length dynamic accesses with CFG splitting.
  - `asan_expand_mark_ifn` converts stack poison/unpoison markers either into direct shadow stores for small ranges or runtime calls for larger ranges; in HWASAN mode it rewrites the marker into `CFN_HWASAN_MARK`.
  - `asan_expand_poison_ifn` turns SSA poison markers into shadow variables and mismatch-reporting/checking logic.
- Stack/global instrumentation:
  - `asan_emit_stack_protection` emits RTL prologue/epilogue code for stack redzones, fake-stack use-after-return support, frame descriptors, and shadow clearing.
  - `asan_emit_allocas_unpoison` emits a runtime unpoison call for dynamic allocas.
  - `asan_protect_global` decides whether a global/string constant needs padding and registration.
  - `asan_finish_file` scans variables and constant-pool strings, builds `__asan_global` descriptor arrays, and emits ctor/dtor registration code.
  - `hwasan_finish_file` emits the HWASAN module initializer except in kernel mode.
- Stack-tagging support:
  - `hwasan_record_frame_init`, `hwasan_frame_base`, `hwasan_record_stack_var`, `hwasan_emit_prologue`, and `hwasan_emit_untag_frame` cooperate with stack expansion to assign and clear per-object tags.

## Dependencies

- Core GCC IR and passes: `tree.h`, `gimple.h`, `tree-pass.h`, `gimple-iterator.h`, `ssa.h`, `tree-ssa.h`, `cfgloop.h`, `cfghooks.h`.
- RTL and expansion: `rtl.h`, `emit-rtl.h`, `expr.h`, `explow.h`, `optabs.h`, `output.h`.
- Symbol and TU integration: `cgraph.h`, `varasm.h`, `stor-layout.h`.
- Sanitizer and builtin infrastructure: `asan.h`, `ubsan.h`, `builtins.h`, `sanitizer.def`.
- Target hooks: `target.h`, `tm_p.h`, especially `targetm.asan_*` and `targetm.memtag.*`.
- Utilities: `alias.h`, `fold-const.h`, `fnmatch.h`, `diagnostic-core.h`.

## Integration points

- Called from GCC middle-end passes through `make_pass_asan` / `make_pass_asan_O0`.
- Interacts with cfgexpand and stack layout via `asan_emit_stack_protection`, `hwasan_record_stack_var`, `hwasan_emit_prologue`, and `hwasan_emit_untag_frame`.
- Supplies sanitizer builtins for front ends that have not already declared them using `initialize_sanitizer_builtins`.
- Depends on libasan/libhwasan runtime symbol names and ABI details such as stack magic values, `__asan_global` layout, and mem-intrinsic wrapper naming.
- Uses target hooks for shadow offset computation and hardware tag composition/tagging instructions.

## Risks

- This file hard-codes ABI-sensitive constants and runtime entrypoint contracts; drift from libsanitizer or target memtag hooks would break correctness.
- Shadow-memory access generation mixes GIMPLE CFG surgery, alignment reasoning, and runtime fallback paths; off-by-one or stale-dominator issues would surface as false positives or missed bugs.
- Deduplication is only scoped to extended basic blocks; unusual CFG rewrites or late passes must preserve assumptions about inserted checks.
- ASan, HWASAN, and memtag share infrastructure but diverge in semantics, especially for globals and non-returning control transfers; regressions can appear when changing shared helpers.
- Module finalization temporarily clears sanitizer flags to avoid self-instrumenting ctors/dtors; incorrect flag restoration would affect later TU instrumentation.

## Test/build signals

- Presence of two passes (`asan` and `asan0`) signals explicit support for optimized and `-O0` pipelines.
- Assertions and checking hooks (`gcc_assert`, `gcc_checking_assert`) are dense around stack layout, callback sizes, and tag arithmetic, indicating heavy reliance on checking builds.
- Runtime integration signals include generated calls to `__asan_init`, `__asan_register_globals`, `__asan_report_*`, `__hwasan_tag_memory`, and `__hwasan_*` access helpers.
- The file includes generated GC support via `#include "gt-asan.h"`, so successful builds also depend on GCC's gengtype pipeline recognizing the GTY-marked globals here.

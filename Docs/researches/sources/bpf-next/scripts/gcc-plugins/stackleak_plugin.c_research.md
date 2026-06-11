# Research: sources/bpf-next/scripts/gcc-plugins/stackleak_plugin.c

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gcc-plugins/stackleak_plugin.c`
Two-pass GCC plugin for stack-depth tracking: a GIMPLE pass inserts `__sanitizer_cov_stack_depth()` calls, and an RTL pass later removes calls from functions that do not need them. Important symbols are `track_frame_size`, `build_for_x86`, `track_function_decl`, `stackleak_instrument_execute()`, `stackleak_cleanup_execute()`, `add_stack_tracking_gcall()/gasm()`, and the pass registrations before `"optimized"` and `"*free_cfg"`. It depends on GCC CFG/GIMPLE/RTL internals, optional `no_caller_saved_registers` support, and x86-specific `current_stack_pointer` conventions for the asm fast path. Main risks are architecture/version sensitivity, pattern-based RTL deletion, and gate logic that excludes specific sections and leaf-function special cases based on kernel-specific assumptions.

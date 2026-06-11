## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABIXML corpus for a libabigail `test-diff-suppr` fixture, representing the “new” ABI side for PR25128. This chunk records exported Android/common-mainline kernel ABI facts: type layouts, typedefs, function declarations, variables, enum values, and ELF symbol IDs.

**Important symbols/configuration:** The chunk is 64-bit C89 ABI data with many `<abi-instr>` units. Visible areas include kprobes/kretprobes, tracepoints, ftrace, ring buffer internals, trace event output/sequence/printk/filter/trigger paths, BPF trace/core/syscall/verifier declarations, irq work, CPU PM, and generated tracepoint variables. Notable ABI-sensitive layouts include `struct kprobe`, `kretprobe`, `ring_buffer`, `ring_buffer_per_cpu`, `ring_buffer_event`, `trace_array`, `trace_event_file`, `filter_pred`, `bpf_verifier_env`, `bpf_reg_state`, and many BPF verifier support structs/enums.

**Dependencies/integration role:** The XML depends on libabigail’s type-id graph: declarations reference earlier and later `type-id-*` nodes, so this chunk is not self-contained. It integrates into the test suite as binary/ABI-tooling input rather than compiled source. Absolute kernel `filepath` attributes preserve original debug-info provenance and line numbers for ABI diagnostics.

**Risks:** Manual edits are high-risk because size/layout offsets, enum numeric values, anonymous unions, flexible or infinite arrays, and ELF symbol IDs are the behavioral payload. Some members appear at boundary or overlapping offsets, such as flexible-style data fields and same-offset entries; consumers may rely on this exact representation. BPF UAPI enum values and verifier struct layouts are especially ABI-sensitive.

**Study notes:** Read this as generated ABI evidence, not kernel source logic. Track symbols by `elf-symbol-id`, layouts by `size-in-bits` plus `layout-offset-in-bits`, and semantic names by `filepath`/line. For diff-suppression tests, the interesting question is usually whether libabigail reports or suppresses a change in these exported types/functions, not whether the kernel implementation is correct.

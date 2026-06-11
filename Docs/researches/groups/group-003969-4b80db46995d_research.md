## `sources/bpf-next/lib/dynamic_debug.c`
- Purpose: runtime control plane for `pr_debug()`/`dev_dbg()` callsites collected in linker sections (`__start___dyndbg`/`__stop___dyndbg`), with procfs/debugfs and boot/module parameter entrypoints.
- Important symbols/config: `struct ddebug_table`, `struct ddebug_query`, `ddebug_change()`, `ddebug_exec_queries()`, class handling via `ddebug_class_map` and `param_set_dyndbg_classes()`, emitters `__dynamic_pr_debug()` / `__dynamic_dev_dbg()` / netdev / ibdev variants; behavior changes under `CONFIG_JUMP_LABEL`, `CONFIG_MODULES`, `CONFIG_NET`, `CONFIG_INFINIBAND`.
- Dependencies/integration: uses global `ddebug_tables` under `ddebug_lock`, module notifiers to add/remove per-module tables, `debugfs`/`procfs` control files, `parse_args()` re-scan of boot cmdline, and static keys for enabling/disabling printing cheaply.
- Risks/study notes: parser is permissive and string-driven, so query semantics matter (`file:func`, anchored `format` with `^`, default exclusion of class-tagged sites unless queried); writes are serialized but matching is linear over all callsites; control input is capped at 4 KiB.

## `sources/bpf-next/lib/dynamic_queue_limits.c`
- Purpose: adaptive byte-queue limit algorithm (`dql`) that raises limits on starvation and lowers them when persistent slack is observed.
- Important symbols/config: `dql_completed()` is the core update path; `dql_check_stall()` inspects a history bit-ring for missing completions; `dql_reset()` and `dql_init()` establish bounds and timing state.
- Dependencies/integration: uses `jiffies`, wrap-safe time helpers, `READ_ONCE`/barriers around queue history, and emits `trace_dql_stall_detected()` for observability.
- Risks/study notes: `BUG_ON(count > num_queued - num_completed)` makes accounting bugs fatal; stall detection is heuristic and concurrency-sensitive; `adj_limit = limit + completed` shows the API tracks absolute completion count, not just a raw queue depth.

## `sources/bpf-next/lib/earlycpio.c`
- Purpose: early-boot scanner for uncompressed `cpio` headers, returning a `struct cpio_data` for the first matching regular file path/prefix before compressed initramfs content.
- Important symbols/config: `enum cpio_fields` describes fixed-width header fields; `find_cpio_data()` parses hex fields, validates magic, aligns name/data to 4-byte boundaries, and optionally reports `nextoff` for iteration.
- Dependencies/integration: depends on `PTR_ALIGN`, kernel string helpers, `MAX_CPIO_FILE_NAME`, and the caller providing a valid in-memory cpio blob.
- Risks/study notes: malformed headers stop scanning early (`goto quit`), only regular files are returned, and long names are truncated with `pr_warn`; for full-file lookup, callers must check that the returned `cd.name` is empty.

## `sources/bpf-next/lib/errname.c`
- Purpose: small errno-to-name lookup used to render symbolic names like `EIO` / `-EIO`.
- Important symbols/config: sparse tables `names_0[]` and `names_512[]`, compile-time guards via `BUILD_BUG_ON_ZERO`, `__errname()` for internal lookup, `errname()` for public signed formatting; special cases for `CONFIG_MIPS` and alias errnos.
- Dependencies/integration: relies on architecture errno numbering from `<linux/errno.h>` and `abs()` from kernel math helpers.
- Risks/study notes: only enumerated errnos return strings, sparse arches waste some table space, and the tables deliberately store `"-EFOO"` so positive inputs can return `name + 1`.

## `sources/bpf-next/lib/error-inject.c`
- Purpose: builds and exposes the whitelist of functions that may be safely overridden by error-injection mechanisms.
- Important symbols/config: global `error_injection_list`, `within_error_injection_list()`, `get_injectable_error_type()`, `populate_error_injection_list()` from `_error_inject_whitelist` linker markers, plus module notifier support and a debugfs `list` seqfile.
- Dependencies/integration: depends on kallsyms size lookup, text-address validation, module lifecycle events, and `DEFINE_SEQ_ATTRIBUTE(ei)` for readout.
- Risks/study notes: population is best-effort and may end early on allocation failure, lookups are linear under a mutex, and module entries are tracked with `priv == mod` for unload cleanup.

## `sources/bpf-next/lib/errseq.c`
- Purpose: lockless error-sequence primitive that lets many readers detect whether a new error has appeared since a prior sample.
- Important symbols/config: bit layout macros `ERRSEQ_SHIFT`, `ERRSEQ_SEEN`, `ERRSEQ_CTR_INC`; public API `errseq_set()`, `errseq_sample()`, `errseq_check()`, `errseq_check_and_advance()`.
- Dependencies/integration: uses `cmpxchg`, `READ_ONCE`, and `MAX_ERRNO`; the low bits hold the encoded errno and upper bits hold a sequence counter.
- Risks/study notes: the counter space is intentionally small and can collide under very frequent updates; shared `since` state is not synchronized here, so callers must lock that separately; `errseq_sample()` hides unseen old errors from new subscribers by returning `0`.

## `sources/bpf-next/lib/extable.c`
- Purpose: common exception-table sort/search helpers for kernel and modules.
- Important symbols/config: `ex_to_insn()` abstracts absolute vs relative table entries; `sort_extable()` sorts by faulting instruction; `search_extable()` does binary search; `trim_init_extable()` drops module init-only entries under `CONFIG_MODULES`.
- Dependencies/integration: depends on `sort()`, `bsearch()`, `within_module_init()`, and optional arch hook `swap_ex_entry_fixup` when exception table entries are relative.
- Risks/study notes: correctness depends on tables being sorted before search, and the relative-entry swap logic is delicate because it must preserve relocation deltas when elements move.

## `sources/bpf-next/lib/fault-inject-usercopy.c`
- Purpose: dedicated fault-injection knob for usercopy paths.
- Important symbols/config: singleton `fail_usercopy.attr`, boot param hook `setup_fail_usercopy()`, optional debugfs creator `fail_usercopy_debugfs()`, and exported predicate `should_fail_usercopy()`.
- Dependencies/integration: built on the generic fault-injection core in `fault-inject.c`; debugfs support is conditional on `CONFIG_FAULT_INJECTION_DEBUG_FS`.
- Risks/study notes: behavior is global rather than per-subsystem, and all policy comes from the shared `fault_attr` semantics.

## `sources/bpf-next/lib/fault-inject.c`
- Purpose: generic fault-injection engine used by multiple failure simulators.
- Important symbols/config: `setup_fault_attr()` parses `interval,probability,space,times`; `should_fail_ex()` applies `fail_nth`, task filter, stacktrace filter, space/interval/probability gates; debugfs helpers create live tuning files; configfs support mirrors the same fields through generated attributes.
- Dependencies/integration: depends on per-CPU PRNG state, atomic counters, optional `CONFIG_FAULT_INJECTION_STACKTRACE_FILTER`, optional debugfs/configfs, and `current->fail_nth` / `task->make_it_fail`.
- Risks/study notes: randomness is intentionally non-cryptographic, `attr->count` is plain mutable state so interval accounting is approximate under concurrency, and live debug/config files can mutate failure policy while code is running.

## `sources/bpf-next/lib/fdt.c`
- Purpose: thin wrapper that compiles the upstream `libfdt` core unit into the kernel with kernel-specific environment definitions.
- Important symbols/config: only visible logic is `#include <linux/libfdt_env.h>` followed by inclusion of `../scripts/dtc/libfdt/fdt.c`.
- Dependencies/integration: all real APIs and behavior live in the included `libfdt` source; this file exists to bind that code to kernel types/macros.
- Risks/study notes: any ABI or semantic change here comes from the imported `scripts/dtc/libfdt/fdt.c`, not this wrapper.

## `sources/bpf-next/lib/fdt_addresses.c`
- Purpose: wrapper for the `libfdt` `fdt_addresses.c` translation unit under kernel build settings.
- Important symbols/config: only `linux/libfdt_env.h` and direct inclusion of `../scripts/dtc/libfdt/fdt_addresses.c` are visible.
- Dependencies/integration: behavior is delegated entirely to the included `libfdt` source.
- Risks/study notes: review actual address-handling logic in the imported file, not here.

## `sources/bpf-next/lib/fdt_empty_tree.c`
- Purpose: wrapper for the `libfdt` `fdt_empty_tree.c` unit.
- Important symbols/config: kernel environment include plus direct source inclusion.
- Dependencies/integration: this is build glue, not an implementation body.
- Risks/study notes: all meaningful logic is outside the visible file in `scripts/dtc/libfdt/fdt_empty_tree.c`.

## `sources/bpf-next/lib/fdt_ro.c`
- Purpose: wrapper for the read-only `libfdt` unit compiled inside the kernel.
- Important symbols/config: includes `linux/libfdt_env.h` then `../scripts/dtc/libfdt/fdt_ro.c`.
- Dependencies/integration: kernel-side `libfdt` behavior comes from the included source.
- Risks/study notes: there is no local logic to audit beyond ensuring the wrapper points at the intended upstream file.

## `sources/bpf-next/lib/fdt_rw.c`
- Purpose: wrapper for the read-write `libfdt` unit.
- Important symbols/config: only environment setup and direct inclusion of `../scripts/dtc/libfdt/fdt_rw.c`.
- Dependencies/integration: serves as a kernel build adapter for the imported `libfdt` implementation.
- Risks/study notes: local change surface is effectively zero.

## `sources/bpf-next/lib/fdt_strerror.c`
- Purpose: wrapper for `libfdt` error-string support.
- Important symbols/config: includes kernel `libfdt` environment header and the upstream `fdt_strerror.c`.
- Dependencies/integration: error-code text generation is defined entirely in the imported source.
- Risks/study notes: any string-table review belongs in `scripts/dtc/libfdt/fdt_strerror.c`.

## `sources/bpf-next/lib/fdt_sw.c`
- Purpose: wrapper for the sequential-write `libfdt` unit.
- Important symbols/config: no local symbols beyond the include pair.
- Dependencies/integration: exists so the kernel can compile the shared `libfdt` implementation with kernel macros/types.
- Risks/study notes: wrapper-only file; implementation details are elsewhere.

## `sources/bpf-next/lib/fdt_wip.c`
- Purpose: wrapper for the `libfdt` `fdt_wip.c` unit.
- Important symbols/config: only environment include and direct inclusion of the imported source.
- Dependencies/integration: contributes another `libfdt` compilation unit into the kernel build.
- Risks/study notes: no visible implementation logic to analyze here.

## `sources/bpf-next/lib/find_bit.c`
- Purpose: generic bitmap-search implementation for architectures that do not supply specialized versions, plus composite helpers (`and`, `andnot`, `or`, nth, random).
- Important symbols/config: macro engines `FIND_FIRST_BIT`, `FIND_NEXT_BIT`, `FIND_NTH_BIT`; exported fallbacks like `_find_first_bit()`, `_find_next_bit()`, `_find_last_bit()`, `__find_nth_bit()`, `find_next_clump8()`, big-endian `*_le` helpers, and `find_random_bit()`.
- Dependencies/integration: depends on core bitops/bitmap helpers (`__ffs`, `__fls`, `BITMAP_*_MASK`, `hweight_long`, `fns`, `bitmap_weight`, `bitmap_get_value8`) and optional arch overrides via `#ifndef find_*`.
- Risks/study notes: macro-heavy control flow is compact but subtle around bounds/masking; not-found is represented as `size`; little-endian search on big-endian systems is implemented by `swab` munging rather than separate data layouts.

## `sources/bpf-next/lib/find_bit_benchmark.c`
- Purpose: loadable benchmark module for C bitmap traversal APIs under dense and sparse workloads.
- Important symbols/config: `test_find_first_bit()`, `test_find_first_and_bit()`, `test_find_next_bit()`, `test_find_next_zero_bit()`, `test_find_last_bit()`, `test_find_nth_bit()`, `test_find_next_and_bit()`, and `find_bit_test()`; bitmaps are `__initdata` and sized by `BITMAP_LEN`.
- Dependencies/integration: uses `ktime_get()`, `get_random_bytes()`, `get_random_u32_below()`, standard bitmap APIs, and returns `-EINVAL` from `module_init()` so it can be reinserted without `rmmod`.
- Risks/study notes: it is a performance harness more than a correctness test, `test_find_first_bit()` destructively clears a copy of the bitmap, and logging uses `pr_err()` for visibility rather than error semantics.

## `sources/bpf-next/lib/find_bit_benchmark_rust.rs`
- Purpose: Rust benchmark module for `BitmapVec::next_bit()` and `next_zero_bit()`.
- Important symbols/config: `Benchmark` module type, helpers `test_next_bit()` / `test_next_zero_bit()`, `find_bit_test()`, and `module!` metadata; uses `BITMAP_LEN` and `SPARSENESS` to mirror dense/sparse scenarios.
- Dependencies/integration: depends on kernel Rust allocation/time/bitmap APIs plus `bindings::__get_random_u32_below()` in a small `unsafe` block; module init returns `Err(code::EINVAL)` to permit repeated insertion.
- Risks/study notes: benchmark coverage is narrower than the C module, allocation failures panic via `expect`, and the explicit `if i == BITMAP_LEN { break; }` is there because hardened Rust bitmap bounds are strict.

## `sources/bpf-next/lib/flex_proportions.c`
- Purpose: tracks exponentially decayed proportions of event classes over time, with global and per-CPU state.
- Important symbols/config: `fprop_global_init()/destroy()`, `fprop_new_period()`, `fprop_local_init_percpu()/destroy_percpu()`, `fprop_reflect_period_percpu()`, `__fprop_add_percpu()`, `fprop_fraction_percpu()`, `__fprop_add_percpu_max()`, and `PROP_BATCH`.
- Dependencies/integration: built on `percpu_counter`, `seqcount`, IRQ disabling around global period updates, and raw spinlocks for per-CPU local state aging.
- Risks/study notes: callers must ensure period transitions are not concurrent, lazy per-class aging means reads can trigger state updates, and counters are clamped so fractions remain sensible even with percpu counter error; the global event counter starts at `1` to avoid zero-denominator special cases.

## `sources/bpf-next/lib/fonts/Kconfig`
- Purpose: Kconfig menu for built-in console font selection.
- Important symbols/config: top-level `FONT_SUPPORT` and `FONTS`, per-font booleans like `FONT_8x16`, `FONT_SUN8x16`, `FONT_TER16x32`, and `FONT_AUTOSELECT` which defaults to `FONT_8x16` when no explicit alternative is enabled.
- Dependencies/integration: selections are gated by console/display configs such as `FRAMEBUFFER_CONSOLE`, `DRM_PANIC`, `DRM_CLIENT_LOG`, `STI_CONSOLE`, `BOOTX_TEXT`, `EARLYFB`, and architecture symbols like `SPARC`.
- Risks/study notes: dependency/default logic is dense and can auto-enable a fallback font unexpectedly; several entries explicitly warn that not all drivers support them.

## `sources/bpf-next/lib/fonts/Makefile`
- Purpose: builds the font library object and selected built-in font data objects.
- Important symbols/config: `font-y := fonts.o`, optional `font_rotate.o` behind `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION`, per-font object selection from `CONFIG_FONT_*`, and `obj-$(CONFIG_FONT_SUPPORT) += font.o`.
- Dependencies/integration: ties Kconfig choices to actual linked objects and assembles them into a single `font.o` library object.
- Risks/study notes: the file order is documented as “sorted by Family-Size,” so reordering may matter for maintainability or any code assuming a stable registration order.

## `sources/bpf-next/lib/fonts/font.h`
- Purpose: local shared definitions for built-in font assets.
- Important symbols/config: `FONT_EXTRA_WORDS`, packed `struct font_data { unsigned int extra[4]; unsigned char data[]; }`, and integer indices like `FONT10x18_IDX`, `VGA8x16_IDX`, `TER16x32_IDX`.
- Dependencies/integration: includes `<linux/font.h>` and provides the metadata layout used by generated/static font blobs such as `font_10x18.c`.
- Risks/study notes: the numeric indices behave like an internal ABI for consumers of `struct font_desc`, and the packed flexible-array layout must stay consistent with readers that interpret `extra[]`.

## `sources/bpf-next/lib/fonts/font_10x18.c`
- Purpose: embeds the 10x18 bitmap font and publishes its descriptor.
- Important symbols/config: `FONTDATAMAX 9216`, static `fontdata_10x18` containing the raw glyph table in `struct font_data`, and exported `const struct font_desc font_10x18` with `.idx = FONT10x18_IDX`, `.width = 10`, `.height = 18`, `.charcount = 256`, and SPARC-specific `.pref`.
- Dependencies/integration: depends on `font.h` for the blob layout and index constants; consumers will use the `font_desc` metadata plus the raw `data` pointer.
- Risks/study notes: this file is almost entirely immutable data, so review risk is data integrity rather than control flow; `FONTDATAMAX` must remain consistent with the glyph blob size, and any corruption would surface as rendering defects rather than obvious logic failures.

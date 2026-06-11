## `sources/bpf-next/kernel/locking/test-ww_mutex.c`
- Purpose: loadable selftest module for `ww_mutex` APIs, exercising both wound-wait (`ww_class`) and wait-die (`wd_class`) behavior via init-time tests and a sysfs retrigger hook.
- Important symbols: `DEFINE_WD_CLASS(wd_class)`, `DEFINE_WW_CLASS(ww_class)`, global workqueue `wq`, `run_tests_store()` sysfs entry, and test families `test_mutex()`, `test_aa()`, `test_abba()`, `test_cycle()`, `stress()`.
- Concurrency model: tests coordinate worker threads with `work_struct`, `completion`, and shared `ww_acquire_ctx`; `test_abba*` and `test_cycle*` explicitly induce deadlock patterns and verify `-EDEADLK` handling or recovery via `ww_mutex_lock_slow()`.
- Dependencies/integration: depends on core `ww_mutex` APIs, workqueues, kernel RNG, and `CONFIG_DEBUG_WW_MUTEX_SLOWPATH` for deadlock injection suppression through `ww_acquire_init_noinject`.
- Risks/study notes: `stress()` uses a non-obvious `for (n = 0; nthreads; n++)` countdown pattern; tests are sensitive to scheduler timing and use timeouts rather than strict determinism. Good entry point for understanding expected API contracts and return codes.

## `sources/bpf-next/kernel/locking/ww_mutex.h`
- Purpose: shared internal helpers implementing waiter ordering, ownership inspection, wound/wait-die policy checks, and fastpath context attachment for `ww_mutex`.
- Important symbols: abstraction macros `MUTEX`, `MUTEX_WAITER`, `WAIT_LOCK`; waiter walkers `__ww_waiter_first/next/prev/last`; policy helpers `__ww_ctx_less()`, `__ww_mutex_die()`, `__ww_mutex_wound()`, `__ww_mutex_check_kill()`, `__ww_mutex_add_waiter()`, `ww_mutex_set_context_fastpath()`, `__ww_mutex_unlock()`.
- Configuration split: `#ifndef WW_RT` maps to regular `mutex` wait lists; `#else` maps to `rt_mutex` waiter RB trees and different owner/waiter semantics.
- Dependencies/integration: tightly coupled to underlying mutex/rtmutex internals, lockdep, wake queues, and `ww_acquire_ctx` state (`stamp`, `acquired`, `wounded`, `contending_lock`, `is_wait_die`).
- Risks/study notes: correctness hinges on memory barriers around `ww->ctx` and waiter visibility, plus strict ordering assumptions that a wait list never mixes wait-die and wound-wait classes. This file is the policy core for deadlock avoidance semantics.

## `sources/bpf-next/kernel/locking/ww_rt_mutex.c`
- Purpose: RT-backed `ww_mutex` implementation layer, reusing `rtmutex.c` by defining `WW_RT` and exporting the public `ww_mutex_*` operations.
- Important symbols: `ww_mutex_trylock()`, internal `__ww_rt_mutex_lock()`, `ww_mutex_lock()`, `ww_mutex_lock_interruptible()`, `ww_mutex_unlock()`.
- Behavior: resets `ww_ctx->wounded` when no locks are held, rejects recursive acquire with `-EALREADY`, uses `ww_mutex_set_context_fastpath()` on immediate acquisition, and delegates contended paths to `rt_mutex_slowlock()`.
- Dependencies/integration: depends on RT mutex internals (`__rt_mutex_trylock`, `rt_mutex_try_acquire`, `rt_mutex_slowlock`, `__rt_mutex_unlock`) and lockdep nesting via `ww_ctx->dep_map`.
- Risks/study notes: the WW policy is layered onto RT ownership/PI rules, so context bookkeeping must stay aligned with rtmutex acquisition and release ordering.

## `sources/bpf-next/kernel/module/Kconfig`
- Purpose: configuration surface for kernel module support, including loading/unloading, versioning, signing, compression, debug instrumentation, namespace import enforcement, and module lookup optimizations.
- Important symbols/configs: top-level `MODULES`; debug knobs `MODULE_DEBUG`, `MODULE_STATS`, `MODULE_DEBUG_AUTOLOAD_DUPS`; lifecycle knobs `MODULE_UNLOAD`, `MODULE_FORCE_UNLOAD`; ABI/versioning knobs `MODVERSIONS`, `GENKSYMS`, `GENDWARFKSYMS`, `EXTENDED_MODVERSIONS`; security knobs `MODULE_SIG*`, `MODULE_COMPRESS*`, `MODULE_ALLOW_MISSING_NAMESPACE_IMPORTS`; lookup optimization `MODULES_TREE_LOOKUP`.
- Integration role: gates which objects build in `kernel/module/Makefile` and which code paths are active in `main.c`, `signing.c`, `decompress.c`, `stats.c`, `dups.c`, `tree_lookup.c`, and tracking/debug files.
- Risks/study notes: many options affect on-disk and runtime module ABI expectations, especially `MODVERSIONS`, compression/signing combinations, and force/ignore behaviors. `GENDWARFKSYMS` has strict tooling/debug-info constraints.

## `sources/bpf-next/kernel/module/Makefile`
- Purpose: build manifest for the module subsystem objects.
- Important symbols: unconditional objects `main.o`, `strict_rwx.o`, `kmod.o`; conditional objects tied directly to Kconfig (`dups.o`, `decompress.o`, `signing.o`, `livepatch.o`, `tree_lookup.o`, `debug_kmemleak.o`, `kallsyms.o`, `procfs.o`, `sysfs.o`, `kdb.o`, `version.o`, `tracking.o`, `stats.o`).
- Integration role: maps feature configs to compiled implementation units; `KCOV_INSTRUMENT_main.o := n` explicitly disables KCOV instrumentation for the loader core.
- Risks/study notes: useful index for subsystem decomposition and for locating which configs materially change loader behavior.

## `sources/bpf-next/kernel/module/debug_kmemleak.c`
- Purpose: suppress kmemleak scanning for module memory ranges that should not be scanned.
- Important symbols: `kmemleak_load_module()`.
- Behavior: iterates module memory types and calls `kmemleak_no_scan()` for writable, non-executable areas except `MOD_DATA`/`MOD_INIT_DATA`, using `mod->mem[type].is_rox` to distinguish mappings.
- Dependencies/integration: invoked from `layout_and_allocate()` in `main.c` under `CONFIG_DEBUG_KMEMLEAK`.
- Risks/study notes: tiny file, but it encodes which module memory regions are considered false-positive-prone for leak scanning.

## `sources/bpf-next/kernel/module/decompress.c`
- Purpose: in-kernel decompression path for compressed modules loaded via `finit_module(..., MODULE_INIT_COMPRESSED_FILE)`.
- Important symbols: page-array growth helpers `module_extend_max_pages()` and `module_get_next_page()`, per-format decompressors `module_gzip_decompress()`, `module_xz_decompress()`, `module_zstd_decompress()`, public `module_decompress()` and `module_decompress_cleanup()`, sysfs `compression` attribute.
- Configuration split: exactly one of `CONFIG_MODULE_COMPRESS_GZIP/XZ/ZSTD` selects the implementation and `MODULE_COMPRESSION` string.
- Dependencies/integration: fills `load_info.pages/hdr/len`; uses `vmap()` to expose decompressed pages as a contiguous module image for the normal loader in `main.c`; optionally records `compressed_len` for `CONFIG_MODULE_STATS`.
- Risks/study notes: decompression works page-by-page into highmem pages and trusts format-specific end-of-stream checks. Cleanup correctness is important because failures can happen after partial page allocation and mapping.

## `sources/bpf-next/kernel/module/dups.c`
- Purpose: debug/mitigation layer for duplicate `request_module()` autoload requests, reducing redundant userspace `modprobe` races.
- Important symbols: global list `dup_kmod_reqs`, `struct kmod_dup_req`, lookup `kmod_dup_request_lookup()`, public API `kmod_dup_request_exists_wait()` and `kmod_dup_request_announce()`, module parameter `module.enable_dups_trace`.
- Behavior: tracks first synchronous request per module name, lets later synchronous duplicates wait for its completion and share its return code, and lets nowait duplicates bail quickly; entries are completed asynchronously then deleted via delayed work.
- Dependencies/integration: called from `kmod.c` around `call_modprobe()`, protected by `kmod_dup_mutex` plus RCU list traversal.
- Risks/study notes: name matching is length+`memcmp`; duplicate suppression is heuristic and intentionally does not persist once userspace should already know the module is loaded. Comments document virtual-memory pressure as the design driver.

## `sources/bpf-next/kernel/module/internal.h`
- Purpose: private umbrella header for the module loader subsystem, defining shared types, feature stubs, loader metadata, and cross-file APIs.
- Important symbols: `struct load_info`, `struct kernel_symbol`, `struct find_symbol_arg`, `struct module_use`, `struct mod_tree_root`, duplicate-load enum `fail_dup_mod_reason`, statistics and taint-tracking structs, many `CONFIG_*`-guarded declarations/stubs.
- ABI/config details: `SH_ENTSIZE_*` macros steal high bits of `sh_entsize` to encode `mod_mem_type`; `load_info` carries both parsed ELF state and decompression bookkeeping.
- Dependencies/integration: included by nearly every file in `kernel/module/`; centralizes optional feature hooks so `main.c` can call helpers without repeated `#ifdef` clutter.
- Risks/study notes: good map of subsystem boundaries. The `sh_entsize` overloading is subtle and fundamental to section layout flow.

## `sources/bpf-next/kernel/module/kallsyms.c`
- Purpose: module symbol-table retention, compaction, and lookup support for kallsyms-style symbol resolution.
- Important symbols: export lookup helpers `lookup_exported_symbol()`/`is_exported()`, symbol typing `elf_type()`, filters `is_core_symbol()`, layout/build functions `layout_symtab()` and `add_kallsyms()`, runtime lookup APIs `module_address_lookup()`, `lookup_module_symbol_name()`, `module_get_kallsym()`, `module_kallsyms_lookup_name()`, `module_kallsyms_on_each_symbol()`.
- Behavior: keeps a full temporary symbol table in init memory plus a reduced core-only copy for post-init use; computes per-symbol type chars similar to `nm`.
- Dependencies/integration: fed by `main.c` after relocation; uses `struct mod_kallsyms`, build-id parsing, RCU-safe module iteration, and module memory ranges to derive symbol extents.
- Risks/study notes: symbol lookup is linear within a module for nearest-symbol resolution; correctness depends on timely switch from init kallsyms to `core_kallsyms` in `do_init_module()`.

## `sources/bpf-next/kernel/module/kdb.c`
- Purpose: KDB-side `lsmod` implementation.
- Important symbols: `kdb_lsmod()`.
- Behavior: iterates `modules`, skips `MODULE_STATE_UNFORMED`, prints per-memory-class sizes and base addresses, state, and dependency list from `source_list`; optionally includes refcount when unload is enabled.
- Dependencies/integration: compiled only with `CONFIG_KGDB_KDB`, using shared module list state from `main.c`.
- Risks/study notes: diagnostic-only, but it exposes the runtime memory layout model (`MOD_TEXT`, `MOD_RODATA`, `MOD_RO_AFTER_INIT`, `MOD_DATA`) clearly.

## `sources/bpf-next/kernel/module/kmod.c`
- Purpose: kernel-side autoload frontend implementing `__request_module()`.
- Important symbols: concurrency limiter `kmod_concurrent_max`, `modprobe_path`, `call_modprobe()`, exported `__request_module()`.
- Behavior: formats module name, enforces `security_kernel_module_request()`, limits concurrent helper invocations with a semaphore and timeout, emits tracepoint `trace_module_request`, optionally deduplicates via `kmod_dup_request_exists_wait()`, and invokes userspace through `call_usermodehelper_exec()`.
- Dependencies/integration: ties together module request sites across the kernel, userspace `modprobe`, trace/events/module, and duplicate-request debug support.
- Risks/study notes: success from `modprobe` does not guarantee the module stayed loaded; callers must re-check service availability. Busy-timeout logic is a recursive-dependency safety valve.

## `sources/bpf-next/kernel/module/livepatch.c`
- Purpose: preserve ELF metadata needed by livepatch modules after normal init-memory teardown.
- Important symbols: `copy_module_elf()`, `free_module_elf()`.
- Behavior: deep-copies the ELF header, section header table, and section-name strings into `mod->klp_info`, records the symbol-table section index, and repoints that section’s `sh_addr` at the permanent `core_kallsyms.symtab`.
- Dependencies/integration: used only under `CONFIG_LIVEPATCH`; called from `main.c` after sysfs setup and freed on module teardown.
- Risks/study notes: this file explains why livepatch modules need more persistent metadata than ordinary modules.

## `sources/bpf-next/kernel/module/main.c`
- Purpose: core module loader/unloader implementation covering ELF validation, layout, relocation, symbol resolution, tainting, sysfs/proc-visible lifecycle, init/exit sequencing, and address lookup.
- Important symbols/configuration: global `module_mutex`, `modules` list, `mod_tree`, sysctls `modprobe` and `modules_disabled`, loader pipeline functions `elf_validity_cache_*()`, `layout_and_allocate()`, `simplify_symbols()`, `apply_relocations()`, `post_relocation()`, `load_module()`, `do_init_module()`, `free_module()`, syscalls `init_module`, `finit_module`, `delete_module`, and many exported helpers (`find_symbol`, `find_module_all`, `__module_address`, `module_put`, etc.).
- Integration role: this is the subsystem hub. It consumes helpers from `version.c`, `signing.c`, `strict_rwx.c`, `kallsyms.c`, `sysfs.c`, `tree_lookup.c`, `livepatch.c`, `tracking.c`, `debug_kmemleak.c`, `decompress.c`, and architecture hooks.
- Key mechanics: validates ELF structure before trusting section pointers; rewrites section headers to point into the temp image; encodes destination offsets into `sh_entsize`; allocates final executable/data memory via `execmem`; resolves external symbols against kernel and module exports; transitions module states `UNFORMED -> COMING -> LIVE -> GOING`; uses RCU to protect readers during list/tree updates.
- Risks: this code is full of lifetime and ordering hazards. Duplicate-load handling, RCU synchronization, refcounting, delayed freeing of init memory, namespace/version enforcement, and strict RWX transitions all interact. Many failure labels unwind partially constructed state; these paths matter as much as the success path.
- Study notes: read this file as a pipeline: copy/read -> signature -> ELF validation -> early checks -> allocate/move -> reserve uniqueness -> percpu/unload/sysfs metadata -> symbol/relocation -> finalize protections -> init call -> async init-memory retirement.

## `sources/bpf-next/kernel/module/procfs.c`
- Purpose: `/proc/modules` implementation.
- Important symbols: seq operations `modules_op`, `modules_open()`, `m_show()`, helper `print_unload_info()`.
- Behavior: holds `module_mutex` for iteration, skips unformed modules, reports total module size, unload/dependency info, state string, optionally text base address depending on `kallsyms_show_value()`, and taint flags.
- Dependencies/integration: user-visible status view backed by the module list and usage links maintained in `main.c`.
- Risks/study notes: format compatibility matters because userland tools parse this file; note the deliberate trailing comma in dependency printing.

## `sources/bpf-next/kernel/module/signing.c`
- Purpose: enforce and expose module signature verification policy.
- Important symbols: module parameter `module.sig_enforce`, exported `is_module_sig_enforced()`, `set_module_sig_enforced()`, `mod_verify_sig()`, `module_sig_check()`.
- Behavior: detects signature marker, strips trailer, validates `struct module_signature`, verifies PKCS#7 against the secondary keyring, marks `info->sig_ok`, and decides whether missing/unsupported keys are fatal based on enforcement/lockdown policy.
- Dependencies/integration: called very early in `load_module()` before ELF parsing; delegates low-level trailer sanity to `module_signature.c`.
- Risks/study notes: “mangled” modules loaded with ignore-version/vermagic flags are rejected from signature validation because the signed bytes no longer match.

## `sources/bpf-next/kernel/module/stats.c`
- Purpose: debugfs-backed accounting for module load sizes, failure modes, and duplicate-load waste.
- Important symbols: global atomics like `total_mod_size`, `invalid_kread_bytes`, `failed_becoming`, `failed_load_modules`; duplicate-failure list `dup_failed_modules`; helpers `mod_stat_bump_invalid()`, `mod_stat_bump_becoming()`, `try_add_failed_module()`, debugfs reader `read_file_mod_stats()`.
- Behavior: tracks cumulative sizes and failure counters, including extra costs from decompression; maintains per-module duplicate-failure counts and reasons (`FAIL_DUP_MOD_BECOMING`, `FAIL_DUP_MOD_LOAD`).
- Dependencies/integration: hooks are called from `main.c` and depend on `CONFIG_MODULE_STATS` and `mod_debugfs_root`.
- Risks/study notes: mostly diagnostic, but the comments explain the loader’s virtual-memory cost model very clearly and are valuable for understanding why duplicate suppression exists.

## `sources/bpf-next/kernel/module/strict_rwx.c`
- Purpose: enforce final module page permissions and reject ELF sections with invalid write+execute flags.
- Important symbols: `module_enable_text_rox()`, `module_enable_rodata_ro()`, `module_enable_rodata_ro_after_init()`, `module_enable_data_nx()`, `module_enforce_rwx_sections()`, `module_mark_ro_after_init()`.
- Behavior: toggles permissions with `execmem_restore_rox()` or `set_memory_*()` depending on mapping type and `CONFIG_STRICT_MODULE_RWX`; tags selected sections like `.data..ro_after_init` and `__jump_table` with `SHF_RO_AFTER_INIT` for layout placement.
- Dependencies/integration: invoked during formation and after init in `main.c`.
- Risks/study notes: important security boundary. It assumes the section-classification and allocation logic in `main.c` are correct; otherwise permissions can be too weak or applied to the wrong ranges.

## `sources/bpf-next/kernel/module/sysfs.c`
- Purpose: create and tear down `/sys/module/<name>` state, including section addresses, notes, holders, parameters, and modinfo attributes.
- Important symbols: section attribute builders `add_sect_attrs()`/`remove_sect_attrs()`, note builders `add_notes_attrs()`/`remove_notes_attrs()`, usage-link helpers `add_usage_links()`/`del_usage_links()`, modinfo helpers `module_add_modinfo_attrs()`/`module_remove_modinfo_attrs()`, public `mod_sysfs_setup()`, `mod_sysfs_teardown()`, `init_param_lock()`.
- Behavior: under `CONFIG_KALLSYMS`, exports loaded section addresses as binary sysfs files and note sections as readable blobs; builds only the modinfo attrs whose `test()` passes.
- Dependencies/integration: driven from `main.c` after parameter parsing; relies on `module_kset`, shared modinfo descriptors from `main.c`, and dependency links from `module_use`.
- Risks/study notes: teardown order matters because sysfs objects can outlive casual assumptions; `mod_kobject_put()` waits synchronously for kobject release.

## `sources/bpf-next/kernel/module/tracking.c`
- Purpose: track unloaded tainted modules for diagnostics.
- Important symbols: `unloaded_tainted_modules` list, `try_add_tainted_module()`, `print_unloaded_tainted_modules()`, optional debugfs seq file setup.
- Behavior: records module name, taint mask, and unload count when a tainted module is freed; coalesces repeated unloads of the same name/taint combination.
- Dependencies/integration: called from `free_module()` in `main.c`; exports both printk output and `debugfs/modules/unloaded_tainted`.
- Risks/study notes: list growth is unbounded in the visible code; this is acceptable for diagnostics but worth noting.

## `sources/bpf-next/kernel/module/tree_lookup.c`
- Purpose: fast address-to-module lookup using an RCU-friendly latched RB tree.
- Important symbols: comparator helpers `__mod_tree_val()`, `__mod_tree_size()`, `mod_tree_less()`, `mod_tree_comp()`, mutators `mod_tree_insert()`, `mod_tree_remove_init()`, `mod_tree_remove()`, lookup `mod_find()`.
- Configuration: compiled only when `CONFIG_MODULES_TREE_LOOKUP` is enabled, which Kconfig ties to heavy lookup users like perf/tracing/CFI.
- Dependencies/integration: `main.c` maintains coarse bounds in `mod_tree` and delegates exact lookups here from `__module_address()`.
- Risks/study notes: inserts every populated `module_memory` segment, not just text, so callers must still filter by memory type when they need text-only matches.

## `sources/bpf-next/kernel/module/version.c`
- Purpose: module symbol/version compatibility checks and helpers for legacy vs extended modversion formats.
- Important symbols: `check_version()`, `check_modstruct_version()`, `same_magic()`, `modversion_ext_start()`, `modversion_ext_advance()`, exported `module_layout()`.
- Behavior: validates imported symbol CRCs against either `__versions` or extended name/CRC sections; `module_layout` is an exported anchor whose signature changes when core module-related structure layouts change.
- Dependencies/integration: used from `main.c` during early checks and symbol resolution; behavior is gated by `CONFIG_MODVERSIONS`.
- Risks/study notes: if version data is absent, forced-load policy may allow progress and taint instead of hard failure. Extended-version section pairing and iteration are easy to overlook.

## `sources/bpf-next/kernel/module_signature.c`
- Purpose: low-level sanity checking of the appended `struct module_signature` trailer.
- Important symbols: `mod_check_sig()`.
- Behavior: checks that signature length fits inside the file, enforces PKCS#7 `id_type`, and requires all currently unused metadata fields to be zero.
- Dependencies/integration: called by `signing.c` before cryptographic verification.
- Risks/study notes: tiny but security-critical parser. It separates structural validation from trust verification, making failure reasons more precise.

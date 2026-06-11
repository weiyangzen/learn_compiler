## `sources/bpf-next/include/linux/iversion.h`
- Purpose: defines the VFS inode change-attribute (`i_version`) interface, including semantics for kernel-managed vs self-managed filesystems and how observers should compare/query it.
- Important symbols: `I_VERSION_QUERIED`, `I_VERSION_INCREMENT`, `inode_set_iversion*()`, `inode_peek_iversion*()`, `inode_inc_iversion*()`, `inode_query_iversion()`, `inode_maybe_inc_iversion()`, `inode_eq_iversion*()`, `time_to_chattr()`.
- Dependencies: `struct inode` and `atomic64_*` via `<linux/fs.h>`; external implementations of `inode_maybe_inc_iversion()` and `inode_query_iversion()`.
- Integration role: shared contract between VFS, local filesystems, and network filesystems. The low bit of `inode->i_version` is overloaded as an internal “queried” flag, so raw and cooked helpers must not be mixed casually.
- Risks: callers that persist or compare the raw value can mis-handle the embedded flag; filesystems that set `SB_I_VERSION` but fail to update directory namespace changes violate the documented coherency model.
- Study notes: kernel-managed paths shift observable values left by `I_VERSION_QUERIED_SHIFT`; self-managed users like NFS/AFS are expected to use the raw helpers.

## `sources/bpf-next/include/linux/jbd2.h`
- Purpose: master public/internal header for JBD2 journaling, defining on-disk journal layout, in-memory transaction/journal state, feature bits, and the journaling API used by filesystems such as ext4.
- Important symbols/config:
  - On-disk ABI: `journal_header_t`, `commit_header`, `journal_block_tag_t`, `journal_block_tag3_t`, `journal_superblock_t`, block type constants, checksum feature flags.
  - Runtime core types: `handle_t`, `journal_t`, `transaction_t`, `struct jbd2_inode`, `struct jbd2_journal_handle`, `struct journal_s`.
  - Feature helpers: `jbd2_has_feature_*()`, `jbd2_set_feature_*()`, `jbd2_clear_feature_*()`.
  - State/locking: `enum jbd_state_bits`, `j_list_lock`, `j_state_lock`, buffer flag helpers, `jbd_lock_bh_journal_head()`.
- Dependencies: heavy kernel integration through buffer heads, block layer, CRC32C, timers, slab, wait queues, `journal-head.h`, VFS inodes, lockdep, procfs, and architecture-specific jump/IO/barrier helpers.
- Integration role: this is the contract between filesystems and JBD2 for transaction start/stop, metadata access, revoke handling, checkpointing, recovery, and fast commit callbacks.
- Risks:
  - On-disk structures are big-endian and feature-gated; misinterpreting feature bits or tag sizes is format-corrupting.
  - Locking is subtle and documented inline; violating lock order around `j_list_lock`, `b_state_lock`, and `j_state_lock` is a deadlock risk.
  - Several fields are intentionally racy or only valid under specific locks, so “readable struct” does not mean “safe to inspect anywhere.”
- Study notes: this header mixes stable disk-format definitions with non-opaque runtime internals; separate those mentally when reading. Fast commit support is layered in via dedicated fields/callbacks rather than a separate API family.

## `sources/bpf-next/include/linux/jhash.h`
- Purpose: exposes Linux’s adapted Bob Jenkins 32-bit hash routines for byte streams and `u32` arrays.
- Important symbols: `jhash()`, `jhash2()`, `jhash_1word/2words/3words()`, `__jhash_mix`, `__jhash_final`, `JHASH_INITVAL`, `jhash_size()`, `jhash_mask()`.
- Dependencies: `rol32()` from `<linux/bitops.h>` and unaligned access helpers from `<linux/unaligned.h>`.
- Integration role: generic hash primitive for hash tables and lookup structures where a fast non-cryptographic hash is sufficient.
- Risks: result is explicitly endianness-dependent for `jhash()`, so hashes are not portable across architectures or suitable for persistent/interchange formats.
- Study notes: `jhash2()` assumes aligned `u32` input semantics; `jhash()` is the arbitrary-byte fallback.

## `sources/bpf-next/include/linux/jiffies.h`
- Purpose: central kernel timebase header for tick frequency constants, wrap-safe jiffies comparisons, and conversions between jiffies and wall-clock-style units.
- Important symbols/config:
  - Tick constants: `HZ`, `SHIFT_HZ`, `LATCH`, `TICK_USEC`, `MAX_JIFFY_OFFSET`, `INITIAL_JIFFIES`.
  - State: `jiffies`, `jiffies_64`, `get_jiffies_64()`.
  - Wrap-safe comparisons: `time_after*`, `time_before*`, `time_in_range*`, `time_is_*_jiffies*`.
  - Conversions: `jiffies_to_msecs/usecs/nsecs`, `msecs_to_jiffies`, `usecs_to_jiffies`, `secs_to_jiffies`, `timespec64_to_jiffies`.
- Dependencies: generated timing constants, `HZ` from `<asm/param.h>`, vdso jiffies declarations, typecheck/build helpers, time/timex headers.
- Integration role: foundational time arithmetic API for drivers, scheduler-adjacent code, timers, and proc/sysctl interfaces.
- Risks:
  - direct `jiffies` arithmetic without `time_after*()` breaks on wrap;
  - `jiffies_64` is non-atomic on 32-bit, so direct reads are unsafe;
  - conversion helpers intentionally saturate to `MAX_JIFFY_OFFSET`, which matters for timeout semantics.
- Study notes: much of the complexity is compile-time specialization for common `HZ` values to avoid runtime divisions.

## `sources/bpf-next/include/linux/journal-head.h`
- Purpose: defines `struct journal_head`, the per-`buffer_head` JBD/JBD2 attachment carrying journaling state and list links.
- Important symbols: `tid_t`, `transaction_t`, `struct journal_head` fields like `b_jcount`, `b_jlist`, `b_modified`, `b_frozen_data`, `b_transaction`, checkpoint links, and trigger pointers.
- Dependencies: `spinlock_t`, forward declarations for `buffer_head`, JBD2 trigger types, and `transaction_s`.
- Integration role: glue object between the buffer cache and the journal’s transaction/checkpoint machinery.
- Risks: comments make clear that different fields require different locks (`jbd_lock_bh_journal_head`, `b_state_lock`, `j_list_lock`); accidental unlocked access can corrupt journal lists or buffer state.
- Study notes: `b_frozen_data` and `b_committed_data` explain how JBD2 preserves metadata snapshots across commit and allocation/deallocation races.

## `sources/bpf-next/include/linux/joystick.h`
- Purpose: tiny kernel-side wrapper over UAPI joystick definitions, selecting a save-data layout constant based on kernel word size.
- Important symbols: `JS_DATA_SAVE_TYPE` mapped to `JS_DATA_SAVE_TYPE_64` or `_32`.
- Dependencies: `<uapi/linux/joystick.h>` and `BITS_PER_LONG`.
- Integration role: lets in-kernel code choose the userspace-compatible serialization format for joystick state.
- Risks: architecture assumption is strict; any non-32/64-bit `BITS_PER_LONG` is a hard compile error.
- Study notes: no behavior here beyond ABI selection.

## `sources/bpf-next/include/linux/jump_label.h`
- Purpose: defines the static key / jump label API for patchable fast-path branches, including both true jump-label backends and non-patching fallbacks.
- Important symbols/config:
  - Core types: `struct static_key`, `struct static_key_true`, `struct static_key_false`, `struct jump_entry`.
  - Definition macros: `DEFINE_STATIC_KEY_TRUE/FALSE`, array and RO variants, `DEFINE_STATIC_KEY_MAYBE`.
  - Query/control: `static_branch_likely/unlikely`, `static_branch_enable/disable`, `static_branch_inc/dec`, `static_key_*`.
  - `CONFIG_JUMP_LABEL` and `CONFIG_HAVE_ARCH_JUMP_LABEL_RELATIVE` switch layout and behavior.
- Dependencies: atomics, compiler helpers, cleanup guards, architecture jump-label hooks from `<asm/jump_label.h>`.
- Integration role: used throughout the kernel to make rarely-enabled features nearly free on the fast path, including security/debug/trace feature toggles.
- Risks:
  - API deliberately deprecates direct `struct static_key` use in favor of typed wrappers; mixing them defeats type-checked branch macros.
  - runtime enabling/disabling is a very slow path because it patches code globally.
- Study notes: the branch polarity logic depends on both initial key type and likely/unlikely site type; the long comment is the real semantic map.

## `sources/bpf-next/include/linux/jump_label_ratelimit.h`
- Purpose: extends static keys with deferred decrement/rate-limited disable support to avoid excessive code patching churn.
- Important symbols: `struct static_key_deferred`, typed deferred wrappers, `DEFINE_STATIC_KEY_DEFERRED_TRUE/FALSE`, `static_key_slow_dec_deferred`, `static_branch_slow_dec_deferred`, `jump_label_rate_limit()`.
- Dependencies: `jump_label.h`, `workqueue.h`, delayed work support, `CONFIG_JUMP_LABEL`.
- Integration role: intended for user-facing toggles or bursty enable/disable patterns where immediate patching would be too expensive.
- Risks: only meaningful under `CONFIG_JUMP_LABEL`; fallback stubs preserve API shape but not deferred behavior.
- Study notes: deferred wrappers embed both the key and its delayed-work state, so lifetime rules are tied to the containing object.

## `sources/bpf-next/include/linux/jz4740-adc.h`
- Purpose: interface for JZ4740 ADC MFD subdevices to update shared ADC configuration bits.
- Important symbols: `jz4740_adc_set_config()`, config masks like `JZ_ADC_CONFIG_SPZZ`, `*_MASK`, and field builders like `JZ_ADC_CONFIG_DNUM()`, `JZ_ADC_CONFIG_SAMPLE_NUM()`, `JZ_ADC_CONFIG_CLKDIV()`.
- Dependencies: `struct device`; uses `BIT()` and `uint32_t` types expected from broader kernel includes.
- Integration role: lets child drivers coordinate writes to the shared ADC config register without open-coding register layout.
- Risks: visible macro `JZ_ADC_CONFIG_XYZ_OFFSET(dnum)` expands `xyz`, not `dnum`; from this snippet that looks like a typo/bug that would either fail to compile or silently use an unintended identifier.
- Study notes: masks/builders imply a classic shared register interface where callers must preserve unrelated fields via `mask`/`val`.

## `sources/bpf-next/include/linux/jz4780-nemc.h`
- Purpose: public interface for the JZ4780 external memory controller, especially bank typing and assertion control.
- Important symbols: `JZ4780_NEMC_NUM_BANKS`, `enum jz4780_nemc_bank_type`, `jz4780_nemc_num_banks()`, `jz4780_nemc_set_type()`, `jz4780_nemc_assert()`.
- Dependencies: `<linux/types.h>`, `struct device`.
- Integration role: allows NAND/SRAM-related drivers to configure shared NEMC bank behavior.
- Risks: numbering note says actual banks are 1-based despite `NUM_BANKS` being 7; callers must not assume simple zero-based valid-bank iteration.
- Study notes: the API is intentionally narrow, suggesting policy/state ownership stays in the controller driver.

## `sources/bpf-next/include/linux/kallsyms.h`
- Purpose: kernel symbol lookup/formatting interface, with helpers for deciding whether an address is symbolizable and stubs when `CONFIG_KALLSYMS` is off.
- Important symbols: `kallsyms_lookup_name()`, `kallsyms_lookup()`, `kallsyms_on_each_symbol()`, `sprint_symbol*()`, `lookup_symbol_name()`, `KSYM_NAME_LEN`, `KSYM_SYMBOL_LEN`.
- Dependencies: modules, mm, build-id, kernel text-section helpers from `<asm/sections.h>`, and optional function descriptor handling.
- Integration role: consumed by debugging, tracing, oops reporting, module lookup, and KDB/KGDB-adjacent tooling.
- Risks:
  - symbol visibility is policy-controlled by `kallsyms_show_value()`;
  - descriptor-based architectures require dereferencing through module/kernel descriptor helpers before symbol matching.
- Study notes: `is_ksym_addr()` behavior changes with `CONFIG_KALLSYMS_ALL`; without it, many non-text kernel addresses are intentionally excluded.

## `sources/bpf-next/include/linux/kasan-checks.h`
- Purpose: lightweight header exposing explicit KASAN read/write check hooks and compilation-mode-sensitive wrappers.
- Important symbols: `__kasan_check_read()`, `__kasan_check_write()`, `kasan_check_read()`, `kasan_check_write()`.
- Dependencies: KASAN config mode (`GENERIC`, `SW_TAGS`) and `__SANITIZE_ADDRESS__`.
- Integration role: lets code that is uninstrumented or selectively instrumented still ask KASAN to validate a memory access.
- Risks: header comment explicitly warns not to use `__kasan_check_*` in headers; the public distinction is “always available runtime hook” vs “only valid when this TU is sanitized.”
- Study notes: hardware tag KASAN optimizes these away; `kasan_check_byte()` in `kasan.h` is the more universal access check.

## `sources/bpf-next/include/linux/kasan-enabled.h`
- Purpose: centralizes whether KASAN is runtime-switchable or compile-time constant.
- Important symbols: `DECLARE_STATIC_KEY_FALSE(kasan_flag_enabled)`, `kasan_enabled()`, `kasan_enable()`, `kasan_hw_tags_enabled()`.
- Dependencies: static key support and config combinations `CONFIG_ARCH_DEFER_KASAN`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN`.
- Integration role: many KASAN helpers gate their slow-path work on this function instead of open-coding config checks.
- Risks: semantics differ sharply by mode: some builds use a runtime static branch, others hardwire `IS_ENABLED(CONFIG_KASAN)`.
- Study notes: this is the small policy layer that `kasan.h` builds on.

## `sources/bpf-next/include/linux/kasan-tags.h`
- Purpose: defines the tag value ranges used by tag-based KASAN modes.
- Important symbols: `KASAN_TAG_KERNEL`, `KASAN_TAG_INVALID`, `KASAN_TAG_MAX`, `KASAN_TAG_MIN`.
- Dependencies: `CONFIG_KASAN_HW_TAGS`.
- Integration role: shared constants for pointer/memory tag assignment and invalid-tag marking.
- Risks: `KASAN_TAG_MIN` changes by mode (`0xF0` for HW tags, `0x00` otherwise), so code must not assume one contiguous global random-tag range.
- Study notes: this file is pure constants; behavior lives elsewhere.

## `sources/bpf-next/include/linux/kasan.h`
- Purpose: main public KASAN integration header spanning shadow memory, slab/page poisoning, vmalloc tagging/shadowing, mempool reuse checks, reporting, and mode-specific stubs.
- Important symbols/config:
  - vmalloc flags/types: `kasan_vmalloc_flags_t`, `KASAN_VMALLOC_*`.
  - Shadow-memory helpers for software KASAN: `kasan_mem_to_shadow()`, early shadow tables, `kasan_add_zero_shadow()`.
  - Core allocation hooks: `kasan_slab_alloc/free`, `kasan_kmalloc*`, `kasan_krealloc`, `kasan_poison/unpoison_*`.
  - Mempool and byte checks: `kasan_mempool_poison_*`, `kasan_check_byte()`.
  - Reporting/init: `kasan_report()`, `kasan_init_generic/sw_tags/hw_tags()`.
- Dependencies: deep ties to MM/slab/page/vmalloc internals, architecture KASAN hooks, static keys, task stacks, and build-time mode configs.
- Integration role: this is the sanitizer API consumed by allocators and low-level MM code to maintain poisoning/tagging invariants and produce reports.
- Risks:
  - many helpers are only meaningful for specific modes; calling code must understand whether tags, shadow bytes, quarantine, or integrated init are active.
  - comments distinguish allocator-internal temporary unpoisoning from externally visible allocation state; misuse can create false negatives.
- Study notes: the header is heavily layered with inline gates on `kasan_enabled()`, so fast paths compile away when unsupported or disabled.

## `sources/bpf-next/include/linux/kbd_diacr.h`
- Purpose: exports the keyboard accent/diacritic translation table.
- Important symbols: `accent_table[]`, `accent_table_size`.
- Dependencies: `<linux/kd.h>` for `struct kbdiacruc`.
- Integration role: used by keyboard/VT code implementing dead-key and accent composition behavior.
- Risks: global mutable table means callers are likely operating on shared console-wide state, not per-device state.
- Study notes: this is just declaration plumbing; transformation logic is elsewhere.

## `sources/bpf-next/include/linux/kbd_kern.h`
- Purpose: internal keyboard/VT state definitions and helpers for console keyboard modes, locks, LEDs, and function-key tables.
- Important symbols:
  - `struct kbd_struct` fields: `lockstate`, `slockstate`, `ledmode`, `ledflagstate`, `kbdmode`, `modeflags`.
  - mode/lock constants like `VC_XLATE`, `VC_UNICODE`, `VC_CAPSLOCK`, `VC_REPEAT`.
  - helpers such as `vc_kbd_mode()`, `set_vc_kbd_led()`, `chg_vc_kbd_lock()`.
- Dependencies: TTY, interrupt, keyboard core headers, `MAX_NR_FUNC`, console types.
- Integration role: per-virtual-console keyboard policy object used by the VT/keyboard implementation.
- Risks: comments note ABI-sensitive LED ordering shared with `kd.h` ioctls; changing internal bit order would break userspace expectations.
- Study notes: most helpers are raw bit twiddles, so higher-level invariants must be enforced by callers.

## `sources/bpf-next/include/linux/kbuild.h`
- Purpose: helper macros for generating assembly-visible offset/constant metadata from C during build steps.
- Important symbols: `DEFINE()`, `OFFSET()`, `BLANK()`, `COMMENT()`.
- Dependencies: `offsetof()` and inline asm support.
- Integration role: used by generated-offset tooling to emit `->symbol value` lines that scripts can scrape into assembler constants.
- Risks: this is build-system ABI glue; output format changes would break scripts rather than runtime code.
- Study notes: the emitted strings are intentionally assembler comments/data, not executable logic.

## `sources/bpf-next/include/linux/kconfig.h`
- Purpose: preprocessor-only helpers for reasoning about Kconfig booleans/tristates in C/CPP expressions.
- Important symbols: `IS_BUILTIN()`, `IS_MODULE()`, `IS_REACHABLE()`, `IS_ENABLED()`, and low-level macro machinery `__is_defined`, `__or`, `__and`.
- Dependencies: generated `autoconf.h`; config symbols encoded as macros.
- Integration role: ubiquitous feature gating layer for code that must behave differently for built-in vs module vs absent configs.
- Risks: semantics are only correct for bool/tristate config options; using them on other macro values is conceptually wrong.
- Study notes: `IS_REACHABLE()` is stricter than `IS_ENABLED()` and is the right check for callable code linkage.

## `sources/bpf-next/include/linux/kcore.h`
- Purpose: declarations for `/proc/kcore` segment registration and memory classification.
- Important symbols: `enum kcore_type`, `struct kcore_list`, `kclist_add()`, `register_mem_pfn_is_ram()`.
- Dependencies: list infrastructure and `CONFIG_PROC_KCORE`.
- Integration role: lets subsystems contribute memory ranges to the synthetic ELF core image exported by `/proc/kcore`.
- Risks: with `CONFIG_PROC_KCORE` off, registration becomes a no-op, so code must not rely on side effects.
- Study notes: `kcore_list.type` classifies region semantics (`TEXT`, `VMALLOC`, `RAM`, etc.), which is relevant for dump consumers.

## `sources/bpf-next/include/linux/kcov.h`
- Purpose: KCOV coverage-collection interface for per-task and remote coverage, plus sanitizer trace entrypoints.
- Important symbols/config:
  - modes: `enum kcov_mode` with `TRACE_PC`, `TRACE_CMP`, `REMOTE`.
  - context-switch helpers: `kcov_prepare_switch()`, `kcov_finish_switch()`.
  - remote APIs: `kcov_remote_start/stop()`, subsystem convenience helpers.
  - sanitizer hooks: `__sanitizer_cov_trace_pc`, `__sanitizer_cov_trace_cmp*`, `__sanitizer_cov_trace_switch`.
- Dependencies: scheduler/task state, interrupt-context queries, UAPI KCOV definitions, `CONFIG_KCOV`.
- Integration role: used by fuzzing/instrumentation infrastructure and subsystems that want remote coverage attribution.
- Risks:
  - remote coverage nesting is explicitly incomplete; softirq-specific wrappers are a workaround.
  - task switch helpers mutate `task_struct` KCOV mode flags and must be used consistently by scheduler paths.
- Study notes: `kcov_u64` is width-normalized so instrumentation prototypes stay correct on 32-bit kernels.

## `sources/bpf-next/include/linux/kcsan-checks.h`
- Purpose: explicit KCSAN race-checking API plus assertions, scoped-access tracking, and optional barrier instrumentation.
- Important symbols:
  - low-level runtime hooks: `__kcsan_check_access()`, `__kcsan_mb/wmb/rmb/release()`.
  - access-type flags: `KCSAN_ACCESS_*`.
  - control helpers: `kcsan_disable_current()`, atomic region helpers, `kcsan_set_access_mask()`.
  - assertions: `ASSERT_EXCLUSIVE_WRITER`, `ASSERT_EXCLUSIVE_ACCESS`, `ASSERT_EXCLUSIVE_BITS`, scoped variants.
- Dependencies: compiler instrumentation macros, optional weak-memory/barrier instrumentation, list infrastructure via scoped access structs.
- Integration role: lets code annotate concurrency properties beyond what plain data-race detection can infer.
- Risks:
  - behavior depends on both config and whether the current translation unit is built with thread sanitizer instrumentation.
  - assertion macros can suppress/reshape checking expectations; misuse may hide real races.
- Study notes: scoped assertions are stronger because they keep the watched range registered for the whole lexical scope via cleanup attributes.

## `sources/bpf-next/include/linux/kcsan.h`
- Purpose: top-level KCSAN runtime state definition and initialization entrypoint.
- Important symbols: `struct kcsan_ctx` and its fields (`disable_count`, `atomic_next`, nesting state, access mask, scoped access lists), `kcsan_init()`.
- Dependencies: `kcsan-checks.h`, list types, `CONFIG_KCSAN`.
- Integration role: per-thread/per-context bookkeeping consumed by the runtime implementing the checks declared in `kcsan-checks.h`.
- Risks: nested vs flat atomic tracking is intentionally separate; code that annotates synchronization primitives must choose the right model.
- Study notes: weak-memory modeling gets one dedicated `reorder_access`, suggesting the runtime optimizes for low overhead rather than full history.

## `sources/bpf-next/include/linux/kdb.h`
- Purpose: architecture-independent KDB interface: command registration, permissions, entry reasons, global flags, and optional KGDB/KDB runtime APIs.
- Important symbols/config:
  - command model: `kdb_cmdflags_t`, `kdb_func_t`, `kdbtab_t`, enable-bit masks and repeat flags.
  - runtime state: `kdb_flags`, `KDB_FLAG_*`, `kdb_reason_t`, error codes like `KDB_BADADDR`, `KDB_NOPERM`.
  - APIs: `kdb_printf()`, `kdb_register()`, `kdb_unregister()`, `kdb_send_sig()`, `kdb_walk_kallsyms()`.
- Dependencies: lists, SMP, scheduling, atomics, optional `CONFIG_KGDB_KDB` and `CONFIG_KALLSYMS`.
- Integration role: provides the debugger shell’s extensibility and its bridge to printk, CPUs, tasks, and symbol walking.
- Risks:
  - a large amount of functionality compiles away to inert stubs when `CONFIG_KGDB_KDB` is off;
  - command flags mix user permissions and internal behavior bits, so incorrect flag composition can expose unsafe commands.
- Study notes: the “no args shift” mechanism lets the same command have stricter permissions when invoked with arguments.

## `sources/bpf-next/include/linux/kdebug.h`
- Purpose: generic die-notifier interface for architecture fault/exception reporting.
- Important symbols: `struct die_args`, `register_die_notifier()`, `unregister_die_notifier()`, `notify_die()`.
- Dependencies: architecture-specific `enum die_val` and register state from `<asm/kdebug.h>`.
- Integration role: lets subsystems observe fatal/debug exception events in a uniform way across architectures.
- Risks: this is fault-path infrastructure, so notifier users must be extremely conservative about what they do in callbacks.
- Study notes: `die_args` packages trap number, signal, error code, and regs as the standard event payload.

## `sources/bpf-next/include/linux/kdev_t.h`
- Purpose: kernel helpers for encoding/decoding `dev_t` major/minor numbers across old/new filesystem formats.
- Important symbols: `MINORBITS`, `MINORMASK`, `MAJOR()`, `MINOR()`, `MKDEV()`, `old_*`, `new_*`, `huge_*`, `sysv_*`, `print_dev_t()`, `format_dev_t()`.
- Dependencies: UAPI `kdev_t.h`.
- Integration role: shared ABI helpers for filesystem metadata encoding, proc/sysfs display, and legacy compatibility paths.
- Risks: different on-disk encodings have different range limits; callers must pick the matching scheme for the target filesystem or ABI.
- Study notes: `new_encode_dev()` packs split minor bits around the major field; it is not a simple concatenation.

## `sources/bpf-next/include/linux/kern_levels.h`
- Purpose: defines printk loglevel string prefixes and their integer equivalents.
- Important symbols: `KERN_EMERG` through `KERN_DEBUG`, `KERN_CONT`, `KERN_DEFAULT`, `LOGLEVEL_*`.
- Dependencies: none beyond basic preprocessing.
- Integration role: common logging ABI between callers and printk parsing.
- Risks: `KERN_CONT` is documented as early-boot/core-only because continuation lines are not SMP-safe in general.
- Study notes: the string form embeds ASCII SOH + level, which printk parses out of message text.

## `sources/bpf-next/include/linux/kernel-page-flags.h`
- Purpose: extends the UAPI page-flags list with extra kernel-internal/debugging flag numbers.
- Important symbols: `KPF_RESERVED`, `KPF_MLOCKED`, `KPF_OWNER_2`, `KPF_PRIVATE`, `KPF_ARCH*`, `KPF_SOFTDIRTY`.
- Dependencies: `<uapi/linux/kernel-page-flags.h>`.
- Integration role: used by kernel page-inspection/debugging interfaces that need names/indices beyond the strict userspace ABI set.
- Risks: comment explicitly says these are “subject to change”; consumers must not treat them as stable ABI.
- Study notes: this is numbering only, not state definitions.

## `sources/bpf-next/include/linux/kernel.h`
- Purpose: broad umbrella header for core kernel utility types/macros plus scheduler/debug annotations around sleeping, rescheduling, migration, and system state.
- Important symbols/config:
  - reschedule hooks: `might_resched()` variants selected by preemption config and static call/key support.
  - sleep/debug annotations: `might_sleep()`, `cant_sleep()`, `cant_migrate()`, `non_block_start/end()`, `might_fault()`.
  - lifecycle: `do_exit()`, `system_state`, `enum system_states`, `early_boot_irqs_disabled`.
- Dependencies: many generic kernel helper headers, printk, panic, build bugs, static call types, plus byteorder and UAPI kernel defs.
- Integration role: included pervasively as a common denominator for core kernel code.
- Risks:
  - the header itself warns it is an oversized compatibility bucket and should not be gratuitously included from other headers.
  - many macros change behavior drastically under debug/preempt configs, so “no-op in production” assumptions are config-sensitive.
- Study notes: `might_sleep()` deliberately combines lock-debug checking with optional voluntary rescheduling.

## `sources/bpf-next/include/linux/kernel_read_file.h`
- Purpose: standardized API for reading kernel-consumed files and tagging the reason/type of the read for policy/audit purposes.
- Important symbols: `enum kernel_read_file_id`, `kernel_read_file_str[]`, `kernel_read_file_id_str()`, and the four read helpers for `struct file`, path, init namespace path, and fd.
- Dependencies: `struct file`, file I/O types, enum-generation macro pattern.
- Integration role: common entrypoint for loading firmware, modules, kexec images, policies, certificates, etc., typically allowing LSMs to distinguish use cases.
- Risks: the ID list is semantic, not transport-related; callers must choose the correct `READING_*` reason because security policy may depend on it.
- Study notes: the enum/string table are generated from a single macro list to keep them synchronized.

## `sources/bpf-next/include/linux/kernel_stat.h`
- Purpose: per-CPU kernel statistics definitions and accounting helpers for CPU time, interrupts, softirqs, and context switches.
- Important symbols:
  - enums/structs: `enum cpu_usage_stat`, `struct kernel_cpustat`, `struct kernel_stat`.
  - per-cpu exports: `kstat`, `kernel_cpustat`, `kstat_this_cpu`, `kcpustat_cpu()`.
  - helpers: `kstat_incr_softirqs_this_cpu()`, `kstat_cpu_softirqs_sum()`, `kcpustat_field()`, `account_*_time()`.
- Dependencies: percpu, SMP, scheduler, interrupts, vtime, arch IRQ definitions.
- Integration role: shared accounting substrate for `/proc/stat`, scheduler time accounting, irq statistics, and performance tooling.
- Risks: comments note some accessors only make sense with preemption disabled; using raw per-cpu pointers outside that context is unsafe.
- Study notes: virtualization-aware accounting swaps implementations under `CONFIG_VIRT_CPU_ACCOUNTING_*`.

## `sources/bpf-next/include/linux/kernfs.h`
- Purpose: full public interface for kernfs, the pseudo-filesystem layer underlying sysfs-like trees, with its node model, file ops, namespace handling, and root/superblock plumbing.
- Important symbols/config:
  - node model: `struct kernfs_node`, `enum kernfs_node_type`, `enum kernfs_node_flag`, `kernfs_type()`, ID helpers.
  - root/file abstractions: `struct kernfs_root`, `struct kernfs_open_file`, `struct kernfs_ops`, `struct kernfs_syscall_ops`, `struct kernfs_fs_context`.
  - creation/manipulation APIs: `kernfs_create_root()`, `kernfs_create_dir*_ns()`, `__kernfs_create_file()`, `kernfs_create_link()`, `kernfs_activate()`, `kernfs_remove()`, `kernfs_rename_ns()`, `kernfs_notify()`.
  - config/flags: `KERNFS_ROOT_*`, `KERNFS_NS`, hashed lock sizing via `NR_KERNFS_LOCK_BITS`.
- Dependencies: VFS types, IDR/RB tree/list/mutex/rwsem/waitqueue/RCU infrastructure, uid/gid types, poll/mmap/seq_file support.
- Integration role: generic object tree and file-serving layer used by sysfs/cgroup-like subsystems that want filesystem exposure without full VFS locking semantics.
- Risks:
  - reference vs active-reference rules are explicit and easy to misuse;
  - namespace-enabled directories require non-NULL child namespace tags;
  - many operations degrade to `-ENOSYS` stubs when `CONFIG_KERNFS` is off.
- Study notes: the header documents scalability work via hashed global locks, indicating open-file tracking contention was an explicit design concern.

## `sources/bpf-next/include/linux/kexec.h`
- Purpose: main kexec/kdump interface spanning image segments, file-based loaders, purgatory, crash kernels, memory placement, and machine hooks.
- Important symbols/config:
  - segment/image ABI: `struct kexec_segment`, `struct kimage`, `kimage_entry_t`, `KEXEC_*` flags.
  - file mode support: `struct purgatory_info`, `struct kexec_file_ops`, `struct kexec_buf`, loader probe/load/cleanup hooks.
  - core APIs/hooks: `machine_kexec*()`, `kernel_kexec()`, `kexec_add_buffer()`, `kexec_locate_mem_hole()`, ELF helpers, crash helpers.
  - arch-required macros: `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`.
- Dependencies: VM/core dump/crash infrastructure, ELF, randomization for crash dump placement, architecture-specific kexec hooks, verification/signature support, reserved memory handling.
- Integration role: contract between generic kexec core, architecture code, image format loaders, and crash dump support.
- Risks:
  - several fields and hooks are only present under config subsets (`KEXEC_FILE`, `CRASH_DUMP`, `IMA_KEXEC`, `CRASH_HOTPLUG`);
  - structure comments emphasize UAPI layout identity for `struct kexec_segment`, so even small changes are ABI-sensitive.
  - wrong memory-limit/alignment handling is fatal to boot handoff correctness.
- Study notes: the header cleanly separates ordinary segment-based kexec, file-based loaders, ELF image parsing, and crash-kernel extras, but they all converge in `struct kimage`.

## `sources/bpf-next/include/linux/kexec_handover.h`
- Purpose: API for Kexec Handover Object preservation/restoration across boots, including page/folio/vmalloc preservation and subtree exchange.
- Important symbols: `struct kho_scratch`, `kho_is_enabled()`, `is_kho_boot()`, `kho_preserve_*()`, `kho_restore_*()`, `kho_add_subtree()`, `kho_retrieve_subtree()`, `kho_populate()`.
- Dependencies: physical address/types, folio/page abstractions, `CONFIG_KEXEC_HANDOVER`.
- Integration role: higher-level state handoff layer above raw kexec image loading, allowing selected memory-backed objects and metadata blobs to survive into the next kernel.
- Risks: with config disabled almost everything is stubbed or returns `-EOPNOTSUPP`/`NULL`/`ERR_PTR`, so callers must treat it as optional capability.
- Study notes: fallback prototypes use slightly different integer widths for some page-count parameters than the enabled declarations, which is worth watching when reviewing callers for type assumptions.

## `sources/bpf-next/include/linux/key-type.h`
- Purpose: defines the kernel key-type interface used by the key retention service for add/update/match/read/request-key behavior.
- Important symbols:
  - payload parsing/matching: `struct key_preparsed_payload`, `struct key_match_data`.
  - type contract: `struct key_type` with hooks like `preparse`, `instantiate`, `update`, `match_preparse`, `revoke`, `destroy`, `describe`, `read`, asymmetric crypto ops.
  - registration/helpers: `register_key_type()`, `unregister_key_type()`, `key_payload_reserve()`, `key_instantiate_and_link()`, `key_reject_and_link()`, `generic_key_instantiate()`.
- Dependencies: `struct key`, key payload/keyring infrastructure, seq_file, errno, optional asymmetric-key parameter structs.
- Integration role: pluggable backend interface for each key class (keyring, asymmetric keys, etc.) used by kernel and userspace key operations.
- Risks:
  - preparsed payload lifecycle is hook-driven; types providing `preparse()` must correctly pair it with `free_preparse()`.
  - quota accounting is the type’s responsibility via `def_datalen` or `key_payload_reserve()`.
- Study notes: match preprocessing is separate from payload preprocessing, which matters when analyzing lookup performance or custom search semantics.

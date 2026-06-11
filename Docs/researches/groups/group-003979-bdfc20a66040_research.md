## `sources/bpf-next/lib/nlattr.c`
Purpose: core netlink attribute validation, parsing, copying, comparison, and skb attribute construction helpers exported to the kernel.
Important symbols: `nla_attr_len[]`/`nla_attr_minlen[]` encode fixed/min payload sizes; `validate_nla()`, `__nla_validate_parse()`, `__nla_validate()`, and `__nla_parse()` are the main policy engines; `MAX_POLICY_RECURSION_DEPTH` bounds nested-policy recursion; string/memory helpers (`nla_strscpy`, `nla_strdup`, `nla_memcpy`, `nla_memcmp`, `nla_strcmp`) and skb writers/reservers under `CONFIG_NET` provide the public utility layer.
Dependencies: `struct nla_policy`, `netlink_ext_ack`, `nla_*` accessors/macros, `sk_buff`, byte-order helpers, and ratelimited logging from netlink/core headers.
Integration role: this is the enforcement point for attribute shape and semantic constraints before higher-level netlink families consume payloads; it also centralizes buffer layout rules when composing messages.
Risks: strictness is flag-driven, so callers choosing weaker `validate` bits may accept malformed legacy input; nested parsing depends on correct `nested_policy`/`len`; `NLA_UNSPEC` behavior changes with `NL_VALIDATE_UNSPEC`; warnings preserve compatibility for wrong fixed lengths instead of always failing.
Study notes: follow `validate_nla()` by `pt->type` and `pt->validation_type`; note how binary length warnings differ from hard failures; the exported skb helpers are split into unchecked `__nla_*` and checked `nla_*` variants.

## `sources/bpf-next/lib/nmi_backtrace.c`
Purpose: generic support for cross-CPU NMI backtraces on architectures that define `arch_trigger_cpumask_backtrace`.
Important symbols: global `backtrace_mask` tracks CPUs still expected to respond; `backtrace_flag` serializes one in-flight backtrace; `nmi_trigger_cpumask_backtrace()` drives mask setup, local dump, remote trigger, timeout, and stall handling; `nmi_cpu_backtrace()` prints register/stack state and clears the caller’s CPU bit.
Dependencies: CPU masks, NMI/backtrace helpers, `show_regs`, `dump_stack`, `cpu_in_idle()`, printk CPU synchronization, and the optional module parameter `backtrace_idle`.
Integration role: shared infrastructure between arch-specific “raise NMI” logic and generic stack dumping/reporting.
Risks: best-effort only; remote CPUs may not respond within 10 seconds; idle CPUs are skipped unless `backtrace_idle` is true; reentrancy is partly tolerated only for nested NMI paths, not concurrent global triggers.
Study notes: the key contract is that arch `raise()` receives `backtrace_mask` and may rely on `nmi_cpu_backtrace(NULL)` clearing bits as a side effect.

## `sources/bpf-next/lib/notifier-error-inject.c`
Purpose: debugfs-backed fault injection for notifier chains.
Important symbols: signed debugfs file ops `fops_errno`; `notifier_err_inject_callback()` maps notifier `val` to a configured negative errno and returns `notifier_from_errno(err)`; `notifier_err_inject_init()` wires notifier block fields and creates per-action `error` files; exported global `notifier_err_inject_dir` is the root debugfs directory.
Dependencies: `debugfs`, `notifier_block`, `module_init/exit`, and the local header-defined `struct notifier_err_inject`.
Integration role: reusable substrate for specific notifier injector modules such as OF reconfig and PM.
Risks: injection is global/module-visible debug behavior; error values are clamped to `[-MAX_ERRNO, 0]`; if action tables are malformed or missing sentinel termination, iteration would be unsafe.
Study notes: data flow is simple: userspace writes `actions/<name>/error`, callback matches `val`, and notifier chain consumers observe an injected failure.

## `sources/bpf-next/lib/notifier-error-inject.h`
Purpose: shared type/macro definitions for notifier fault injection modules.
Important symbols: `struct notifier_err_inject_action` describes one event-to-error mapping; `NOTIFIER_ERR_INJECT_ACTION(x)` fills `.name` and `.val`; `struct notifier_err_inject` embeds a `notifier_block` followed by a flexible array of actions terminated by an all-zero sentinel.
Dependencies: `debugfs`, `notifier.h`; `atomic.h` is included but not used in the visible snippet.
Integration role: header contract consumed by `notifier-error-inject.c` and specific injector modules.
Risks: flexible-array lifetime/layout is caller-managed; sentinel termination is mandatory.
Study notes: the pattern is intentionally minimal so modules can define a static `struct notifier_err_inject` with inline `.actions`.

## `sources/bpf-next/lib/objagg.c`
Purpose: object aggregation library that deduplicates or nests user-defined objects under “root” objects with optional delta representations.
Important symbols: `struct objagg` owns object hash/list state, root ID allocator, and optional hints; `struct objagg_obj` stores parent/root/delta private pointers, stats, refcount, and inline object bytes; public API centers on `objagg_create/destroy`, `objagg_obj_get/put`, `objagg_stats_get/put`, `objagg_hints_get/put`, and `objagg_hints_stats_get`; aggregation logic flows through user ops `root_create/root_destroy/delta_check/delta_create/delta_destroy`.
Dependencies: `rhashtable`, `ida`, linked lists, sort, tracepoints (`trace/events/objagg.h`), and `linux/objagg.h` types/enums.
Integration role: generic library for subsystems that can compress many similar logical objects into fewer programmed roots plus deltas, with optional offline hint generation for future instances.
Risks: all locking is external; current model only supports roots plus one-level deltas, not arbitrary nesting; hint use can silently fall back if parent assignment fails; root ID allocation semantics depend on hints and `ida_alloc_range()`.
Study notes: read `objagg_obj_init()` for the main decision tree, then `objagg_opt_simple_greedy_fillup_hints()` for optimization strategy; stats distinguish total users from `delta_user_count`, which drives sorting and hint selection.

## `sources/bpf-next/lib/objpool.c`
Purpose: lockless object-pool initializer/finalizer for ring-array-based per-CPU MPMC/FIFO pools.
Important symbols: `objpool_init()` validates limits, rounds object size, computes per-slot capacity, allocates `cpu_slots`, initializes per-CPU slots, and seeds `refcount`; helpers `objpool_init_percpu_slot()` and `objpool_init_percpu_slots()` allocate slot storage plus inline objects, optionally calling `objinit`; teardown uses `objpool_fini_percpu_slots()`, `objpool_free()`, `objpool_drop()`, and `objpool_fini()`.
Dependencies: `linux/objpool.h` for public layout and runtime ops like `objpool_pop()`, plus `kmalloc`, `vmalloc`, percpu/cpu topology, and `refcount_t`.
Integration role: setup/teardown side of a per-CPU pooled object allocator; actual push/pop fast paths live elsewhere.
Risks: partial initialization failure after some per-CPU slot allocations returns immediately, leaving cleanup to caller path through `objpool_fini_percpu_slots()`; object distribution across CPUs is integer-divided and may be uneven; `objpool_drop()` frees the pool only when the last ref disappears.
Study notes: note the allocation strategy: slot metadata and backing objects are contiguous, usually via `vmalloc`, falling back to NUMA-aware `kmalloc_node`.

## `sources/bpf-next/lib/of-reconfig-notifier-error-inject.c`
Purpose: module that injects failures into the OF reconfiguration notifier chain.
Important symbols: module parameter `priority`; static `reconfig_err_inject.actions` enumerates `OF_RECONFIG_*` events; init creates debugfs state via `notifier_err_inject_init()` and registers `of_reconfig_notifier_register()`.
Dependencies: generic notifier-injection library/header and OF notifier APIs.
Integration role: a concrete consumer of the reusable notifier error-injection framework for device-tree reconfiguration testing.
Risks: debugfs directory is removed on register failure, but no extra rollback beyond that; only listed events are injectable.
Study notes: structurally identical to the PM variant; differences are the action table and notifier registration API.

## `sources/bpf-next/lib/oid_registry.c`
Purpose: lookup, parse, and print ASN.1 object identifiers against a compiled-in registry.
Important symbols: `look_up_OID()` hashes raw OID bytes and binary-searches `oid_search_table`/`oid_index`/`oid_data` from included `oid_registry_data.c`; `parse_OID()` validates `ASN1_OID | len | data` framing; `sprint_oid()` renders dotted-decimal text from BER-style OID encoding.
Dependencies: generated/static registry data, ASN.1 constants, kernel formatting helpers.
Integration role: shared X.509/PKCS/ASN.1 support layer for components needing fast OID identification without string parsing.
Risks: `parse_OID()` only validates short-form length equality `v[1] == datasize - 2`; registry lookup returns `OID__NR` for unknown data and callers must treat that as “not found”; `sprint_oid()` returns `-EBADMSG` on malformed continuation bytes.
Study notes: the registry search is ordered by hash, then length, then reverse-byte lexical order; reverse comparison is deliberate because OIDs often differ near the tail.

## `sources/bpf-next/lib/once.c`
Purpose: implementation support for `DO_ONCE()` and `DO_ONCE_SLEEPABLE()` style one-time execution with static-branch disabling after first completion.
Important symbols: `__do_once_start/__do_once_done` use `once_lock`; `__do_once_sleepable_start/__do_once_sleepable_done` use `once_mutex`; `once_disable_jump()` schedules deferred static-key disable via `once_deferred()` and holds a module reference while work runs.
Dependencies: static keys, workqueues, spinlocks/mutexes, module refcounting.
Integration role: low-level helper behind macros in `linux/once.h`, optimizing future calls away after the one-time action succeeds.
Risks: non-sleepable path defers `static_branch_disable()` because immediate patching may be unsafe in atomic context; the sleepable variant disables the branch synchronously and ignores its `mod` argument in the visible implementation.
Study notes: the sparse `__acquire/__release` annotations explain the odd early-return bookkeeping; the `done` flag is authoritative, the static key is just the fast-path eliminator.

## `sources/bpf-next/lib/packing.c`
Purpose: generic bitfield pack/unpack library translating between CPU-native integers/struct fields and arbitrary packed buffer layouts.
Important symbols: `calculate_box_addr()` maps logical byte position to physical offset under `QUIRK_LSW32_IS_FIRST`, `QUIRK_LITTLE_ENDIAN`, and `QUIRK_MSB_ON_THE_RIGHT`; core engines are `__pack()`/`pack()` and `__unpack()`/`unpack()`; deprecated wrapper `packing()` dispatches by `enum packing_op`; `pack_fields_u8/u16` and `unpack_fields_u8/u16` batch field definitions using `PACKED_FIELD` metadata.
Dependencies: bitops, `GENMASK`, `bitrev8`, `linux/packing.h` field descriptors/macros.
Integration role: reusable tooling for protocols/register blocks with non-native bit ordering or sparse packed structs.
Risks: callers must ensure non-overlapping fields for the field-array helpers; `pack()` truncation is only warned in `__pack()` if `uval` exceeds field width; pointer arithmetic on `void *` is GNU C style and kernel-accepted but worth noticing.
Study notes: understand the library in “logical buffer” terms first, then map quirks; the most subtle piece is projecting a byte slice between packed bit positions and the unpacked `u64`.

## `sources/bpf-next/lib/packing_test.c`
Purpose: KUnit coverage for packing/unpacking across many buffer layouts and for the structured field-array helpers.
Important symbols: table-driven `cases[]` exercises all quirk combinations, multiple buffer lengths, aligned and non-aligned fields, and all-ones values; `packing_test_pack()` and `packing_test_unpack()` validate the scalar API; `test_fields[]`, `packing_test_pack_fields()`, and `packing_test_unpack_fields()` verify `pack_fields`/`unpack_fields`.
Dependencies: KUnit and `linux/packing.h`.
Integration role: regression net for the generic packing library, especially around tricky endianness/bit-order combinations.
Risks: tests are deterministic examples, not property/fuzz tests; they assume the public macros resolve correctly for the host compiler and packing header.
Study notes: the explicit expected byte arrays are good reference vectors when reasoning about quirk semantics.

## `sources/bpf-next/lib/parman.c`
Purpose: manager for a linear array partitioned into contiguous priority chunks, where inter-priority order matters but intra-priority order does not.
Important symbols: `struct parman` holds callback ops, selected algorithm, counts, and ordered `prio_list`; only the “lsort” algorithm is present via `parman_lsort_item_add/remove`; helpers shift items up/down between indices using caller-supplied `ops->move`, and resize capacity with `ops->resize`.
Dependencies: `linux/parman.h`, linked lists, external callbacks `resize` and `move`.
Integration role: generic scheduler/allocator helper for hardware tables or arrays that must stay grouped by priority while minimizing reshuffles.
Risks: all concurrency is external; `parman_prio_init()` must be called before using a priority bucket; shrinking occurs opportunistically when spare capacity reaches `resize_step`; item indices are mutable and maintained by the library.
Study notes: addition finds the insertion boundary by scanning existing priorities, then shifts later priority heads down one slot; removal does the reverse by filling holes with the chunk’s last item.

## `sources/bpf-next/lib/parser.c`
Purpose: simple kernel string parser for option tokens, numeric substrings, wildcards, and substring duplication/copying.
Important symbols: `match_one()` implements minimal `%s/%d/%u/%o/%x/%%` pattern matching with up to `MAX_OPT_ARGS`; `match_token()` scans a token table until a pattern matches; numeric converters include `match_int`, `match_uint`, `match_u64`, `match_octal`, `match_hex`; utility helpers are `match_wildcard`, `match_strlcpy`, and `match_strdup`.
Dependencies: `substring_t`, `match_table_t`, `simple_strto*`, `kstrtou*`, `kmemdup_nul`.
Integration role: shared parser used by mount and other string-option consumers that want lightweight token tables instead of full parsers.
Risks: `match_one()` is intentionally limited and not a general format parser; `%s` requires non-empty input; numeric parsing copies into a fixed `NUMBER_BUF_LEN` buffer and returns `-ERANGE` if the substring is too long.
Study notes: matching is positional and exact outside format escapes; `match_wildcard()` is a small backtracking matcher only for `*` and `?`.

## `sources/bpf-next/lib/percpu-refcount.c`
Purpose: scalable reference counting that starts in per-CPU mode and can switch to atomic mode for shutdown/zero detection.
Important symbols: `PERCPU_COUNT_BIAS` prevents premature zero during mode transitions; `percpu_ref_init/exit` allocate per-CPU counters and `struct percpu_ref_data`; switching logic is centered in `__percpu_ref_switch_mode()`, `__percpu_ref_switch_to_atomic()`, `percpu_ref_switch_to_atomic[_sync]()`, and `percpu_ref_switch_to_percpu()`; lifecycle helpers include `percpu_ref_kill_and_confirm()`, `percpu_ref_is_zero()`, `percpu_ref_reinit()`, and `percpu_ref_resurrect()`.
Dependencies: per-CPU allocation, RCU callbacks, global spinlock/waitqueue serialization, and public inline fast paths from `linux/percpu-refcount.h`.
Integration role: used where refcount hot paths need per-CPU scalability but teardown still needs a reliable final release callback.
Risks: kill/switch/reinit are subtle and partially blocking; callers must respect rules around dropping the initial ref before zero is possible; release/confirm callbacks must not sleep; misuse can underflow counts and trigger diagnostics.
Study notes: the core idea is “fast per-CPU increments until shutdown”; read `percpu_ref_switch_to_atomic_rcu()` closely because it explains the ordering and bias arithmetic.

## `sources/bpf-next/lib/percpu_counter.c`
Purpose: fast batched per-CPU counters with a global exact count and hotplug support.
Important symbols: `percpu_counter_set`, `percpu_counter_add_batch`, `percpu_counter_sync`, `__percpu_counter_sum`, `__percpu_counter_compare`, `__percpu_counter_limited_add`, and bulk init/destroy via `__percpu_counter_init_many` / `percpu_counter_destroy_many`; global `percpu_counter_batch` is recomputed from online CPU count.
Dependencies: per-CPU memory, raw spinlocks, CPU hotplug states, optional debugobjects, and `cpu_online_mask | cpu_dying_mask` iteration.
Integration role: widely reusable approximate counter primitive for subsystems where exact atomic updates are too expensive.
Risks: read-vs-sum accuracy depends on batch size; correctness around interrupts differs by `CONFIG_HAVE_CMPXCHG_LOCAL`; users must destroy initialized counters and not access after teardown.
Study notes: two invariants matter: fast path updates only local deltas until threshold, and slow path folds them into `fbc->count`; hotplug dead callback flushes offline CPU deltas back into the global count.

## `sources/bpf-next/lib/percpu_test.c`
Purpose: module self-test for low-level `this_cpu` / `__this_cpu` arithmetic semantics on signed and unsigned per-CPU variables.
Important symbols: `CHECK` macro compares a native variable and the per-CPU value against an expected result; `percpu_test_init()` performs a sequence of add/sub/inc/dec/sub_return operations under `preempt_disable()` and returns `-EAGAIN` so the module unloads immediately.
Dependencies: per-CPU primitives, warnings, module init/exit.
Integration role: validation aid for percpu operation correctness, especially tricky signed/unsigned wrap behavior.
Risks: it is a load-time test module, not a persistent runtime feature; failure surfaces through warnings rather than structured test reporting.
Study notes: the test intentionally exercises wraparound and type-promotion corners, e.g. `unsigned long` decrement to `ULONG_MAX` and `unsigned int` operands applied to signed counters.

## `sources/bpf-next/lib/pldmfw/Makefile`
Purpose: build glue for the PLDM firmware update helper library.
Important symbols/configuration: `obj-$(CONFIG_PLDMFW) += pldmfw.o`.
Dependencies: Kbuild `CONFIG_PLDMFW`.
Integration role: compiles the library only when the PLDM firmware update feature is enabled.
Risks: none in logic; this is a straight one-object gate.
Study notes: the actual parser/update engine is entirely in `pldmfw.c` plus its private header.

## `sources/bpf-next/lib/pldmfw/pldmfw.c`
Purpose: parser and orchestration engine for PLDM firmware package images used to update a device via caller-supplied PLDM operations.
Important symbols: `struct pldmfw_priv` tracks parse state, lists of parsed `records` and `components`, offsets, header metadata, and the matching device record; parsing pipeline is `pldm_parse_header()` -> `pldm_parse_records()` -> `pldm_parse_components()` -> `pldm_verify_header_crc()`; matching/update pipeline is `pldm_find_matching_record()` -> `pldm_send_package_data()` -> `pldm_send_component_tables()` -> `pldm_flash_components()` -> `pldm_finalize_update()`; exported helpers are `pldmfw_op_pci_match_record()` and `pldmfw_flash_image()`.
Dependencies: firmware blobs, CRC32, PCI matching, unaligned little-endian reads, list management, bitmap helpers, and public `struct pldmfw` / `struct pldmfw_ops`.
Integration role: shared library that validates DSP0267-style package structure, picks the relevant device record, then delegates transport/programming details to the embedding driver.
Risks: parsing is offset-based and must reject malformed lengths carefully; component filtering in single-component mode skips non-matching components but still parses them; all parsed string/data pointers alias the firmware blob, so lifetime must not exceed `fw`.
Study notes: this code is strict about structural bounds and header CRC, but descriptor semantic validation is intentionally limited to known TLV length checks; `pldmfw_op_pci_match_record()` treats zero descriptor values as wildcards.

## `sources/bpf-next/lib/pldmfw/pldmfw_private.h`
Purpose: private on-disk layout definitions and traversal macros for PLDM firmware package parsing.
Important symbols: packed structs `__pldm_header`, `__pldmfw_record_info`, `__pldmfw_desc_tlv`, `__pldmfw_record_area`, `__pldmfw_component_info`, and `__pldmfw_component_area`; constants `pldm_firmware_header_id`, `PACKAGE_HEADER_FORMAT_REVISION`, and `PLDM_TIMESTAMP_SIZE`; iteration/traversal macros `pldm_first_*`, `pldm_next_*`, and `pldm_for_each_*`.
Dependencies: UUID and unaligned little-endian access conventions.
Integration role: internal ABI contract between the firmware blob format and `pldmfw.c`; it keeps low-level packed-structure details out of the public interface.
Risks: all multi-byte fields are potentially unaligned and must use `get_unaligned_le*`; iteration macros trust the caller to have validated lengths/counts.
Study notes: these structs deliberately model only the fixed prefix of variable-length records; the comments describe how trailing variable data is laid out.

## `sources/bpf-next/lib/plist.c`
Purpose: implementation of a descending-priority sorted intrusive list with separate node-order and priority-run links.
Important symbols: `plist_add`, `plist_del`, and `plist_requeue` are the exported manipulation primitives; under `CONFIG_DEBUG_PLIST`, internal consistency checkers validate prev/next links and a built-in self-test stress-loads random operations.
Dependencies: `linux/plist.h`, standard list primitives, optional scheduler/ktime/module code for debug self-test.
Integration role: shared priority-list primitive used by scheduler/locking-style code that needs ordered priorities with FIFO-ish handling among equals.
Risks: misuse of empty/non-empty node state triggers warnings/BUGs in debug paths; `plist_requeue()` assumes the node is already in the list.
Study notes: the data structure keeps `node_list` globally ordered while `prio_list` links only the first node of each equal-priority run, which is why add/delete logic is more intricate than a plain sorted list.

## `sources/bpf-next/lib/pm-notifier-error-inject.c`
Purpose: module that injects failures into the PM notifier chain.
Important symbols: module parameter `priority`; static `pm_notifier_err_inject.actions` lists `PM_HIBERNATION_PREPARE`, `PM_SUSPEND_PREPARE`, and `PM_RESTORE_PREPARE`; init/exit register and unregister the PM notifier while managing the debugfs subtree.
Dependencies: generic notifier injection layer and PM notifier APIs.
Integration role: concrete test/debug module layered on the generic notifier error-injection infrastructure.
Risks: only preparation-phase PM events are exposed here; directory cleanup on registration failure is manual.
Study notes: behavior mirrors the OF module almost exactly, making it a good comparison point for the shared framework.

## `sources/bpf-next/lib/radix-tree.c`
Purpose: full radix-tree implementation, including node allocation/preload, insert/lookup/replace/delete, tag propagation, iterators, and IDR support, on top of the historical radix-tree/XArray compatibility layer.
Important symbols: allocator/preload state `radix_tree_node_cachep`, per-CPU `radix_tree_preloads`, `radix_tree_node_alloc()`, `radix_tree_preload()`/`radix_tree_maybe_preload()`; structural operations `radix_tree_extend()`, `radix_tree_shrink()`, `__radix_tree_create()`, `__radix_tree_lookup()`, `radix_tree_insert()`, `__radix_tree_replace()`, `radix_tree_delete[_item]()`; tag APIs `radix_tree_tag_set/clear/get` and iterator engine `radix_tree_next_chunk()`; IDR-specific helpers include `idr_preload()`, `idr_get_free()`, and `idr_destroy()`.
Dependencies: RCU, slab caches, per-CPU preload pools, bitmaps/tags, `xarray.h`, `idr.h`, and CPU hotplug cleanup for preload caches.
Integration role: classic indexed-pointer container and compatibility backend for code not yet fully migrated to XArray/IDR internals.
Risks: concurrency rules differ by API and are subtle, especially around RCU lookups, slot replacement, and tag visibility; internal-entry markers and `RADIX_TREE_RETRY` mean callers must use the proper dereference/retry patterns; IDR mode changes count/tag semantics.
Study notes: reading this is easiest in layers: node representation/internal markers, preload/allocation, root extension/shrinking, CRUD operations, then tag/iterator logic; many helpers exist to preserve old radix-tree semantics while sharing machinery with XArray.

## `sources/bpf-next/lib/radix-tree.h`
Purpose: tiny private header for helpers shared only with XArray-related code.
Important symbols: declarations for `radix_tree_node_cachep` and `radix_tree_node_rcu_free()`.
Dependencies: forward declarations of `kmem_cache` and `rcu_head`.
Integration role: internal companion to `radix-tree.c`, not a public API surface.
Risks: none beyond being intentionally minimal/private.
Study notes: this file mainly exists to avoid exposing these helpers in broader public headers.

## `sources/bpf-next/lib/raid/Kconfig`
Purpose: Kconfig definitions for RAID XOR support and its KUnit tests.
Important symbols/configuration: `XOR_BLOCKS` enables the library; `XOR_BLOCKS_ARCH` is selected/defaulted by architecture capabilities and depends on `XOR_BLOCKS`; `XOR_KUNIT_TEST` depends on `KUNIT` and `XOR_BLOCKS`, defaults to `KUNIT_ALL_TESTS`, and documents its role for validating optimized implementations.
Dependencies: architecture config symbols like `ALTIVEC`, `RISCV_ISA_V`, `X86_64`, etc.
Integration role: compile-time feature gating for the XOR library and associated tests.
Risks: architecture defaults assume matching optimized code is available elsewhere in the tree; tests are optional unless `KUNIT_ALL_TESTS`.
Study notes: `XOR_BLOCKS_ARCH` is a bool, not tristate, and is meant as an optimization selector layered on top of the main tristate library.

## `sources/bpf-next/lib/raid/Makefile`
Purpose: Kbuild entry point for RAID helper libraries in this subtree.
Important symbols/configuration: `obj-y += xor/`.
Dependencies: always descends into the `xor` subdirectory when this directory is built.
Integration role: organizational build glue only.
Risks: none visible.
Study notes: feature gating happens inside `xor/Makefile`, not here.

## `sources/bpf-next/lib/raid/xor/Makefile`
Purpose: Kbuild recipe for the RAID XOR library, architecture-specific accelerators, and tests.
Important symbols/configuration: `obj-$(CONFIG_XOR_BLOCKS) += xor.o`; `xor-y` aggregates generic core objects and prefetch/8regs/32regs variants; per-arch objects are selected by config symbols like `CONFIG_ARM64`, `CONFIG_X86_64`, `CONFIG_CPU_HAS_LSX`; `obj-y += tests/` always descends into tests subdir; arch-specific `CFLAGS_*` add include paths or FPU/Altivec flags.
Dependencies: `CONFIG_XOR_BLOCKS`, `CONFIG_XOR_BLOCKS_ARCH`, arch feature symbols, and toolchain support for the injected flags.
Integration role: central build matrix for generic plus optimized XOR implementations.
Risks: architecture-specific compilation depends on correct compiler flags and source availability; unconditional `obj-y += tests/` means test subtree build inclusion is controlled inside that subtree, not here.
Study notes: `CFLAGS_xor-core.o += -I$(src)/$(SRCARCH)` is only applied when `CONFIG_XOR_BLOCKS_ARCH=y`, so generic core can see arch-specific headers when optimized backends are active.

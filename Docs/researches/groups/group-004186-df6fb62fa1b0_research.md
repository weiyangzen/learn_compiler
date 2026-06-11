## `sources/bpf-next/scripts/gcc-plugins/gcc-common.h`
Compatibility shim for GCC plugins across many GCC releases: it centralizes GCC internal includes, compatibility macros, pass-registration helpers, and wrapper functions for trees, GIMPLE, cgraph/varpool, and IPA. Important symbols are `build_const_char_string()`, `add_type_attr()`, `PASS_INFO`, the cgraph/varpool wrapper macros, and GCC-version guards like `BUILDING_GCC_VERSION < 16000`. Its integration role is foundational: every plugin here depends on it to normalize API drift. Main risk is silent breakage when GCC internals move again, because this header aliases many internal names/macros and assumes specific data-model details such as tree sizes and pass flags.

## `sources/bpf-next/scripts/gcc-plugins/gcc-generate-gimple-pass.h`
Preprocessor template that emits a `gimple_opt_pass` subclass, its `pass_data`, and a `make_<pass>_pass()` factory from `PASS_NAME` plus optional `NO_*`, `PROPERTIES_*`, and `TODO_FLAGS_*` defines. It reduces per-pass boilerplate and is meant to be included, expanded once, then self-cleaned via `#undef`. It depends on `gcc-common.h` types such as `pass_data`, `gimple_opt_pass`, and global `g`. Visible risk: the `NO_EXECUTE` conditional structure is fragile and appears to entangle class closing/factory emission, so that path is worth verifying before relying on it.

## `sources/bpf-next/scripts/gcc-plugins/gcc-generate-ipa-pass.h`
Same pattern as the GIMPLE generator, but for `ipa_opt_pass_d` and the wider IPA callback surface: summary generation, summary I/O, optimization summary I/O, statement fixup, and function/variable transforms. Key configuration is the family of `NO_GENERATE_SUMMARY`, `NO_READ_SUMMARY`, `NO_WRITE_SUMMARY`, `NO_*_TRANSFORM`, `FUNCTION_TRANSFORM_TODO_FLAGS_START`, and property/todo overrides. It integrates IPA plugins with one include-driven instantiation instead of handwritten pass classes. Risk is higher than the RTL/simple generators because the visible preprocessor nesting is complex: `clone()` is coupled to `NO_GATE`, and the `NO_EXECUTE` path should be audited for syntactic/semantic correctness.

## `sources/bpf-next/scripts/gcc-plugins/gcc-generate-rtl-pass.h`
Boilerplate generator for `rtl_opt_pass` subclasses. Important knobs are `PASS_NAME`, optional `NO_GATE`/`NO_EXECUTE`, and the property/todo flag overrides; output is a `pass_data` block plus `make_<pass>_pass()`. It integrates passes late in the GCC pipeline where plugins need RTL rather than GIMPLE. Main study note is that this header is much simpler and more internally consistent than the GIMPLE/IPA generator variants, so it is a good baseline for understanding the pattern.

## `sources/bpf-next/scripts/gcc-plugins/gcc-generate-simple_ipa-pass.h`
Template for `simple_ipa_opt_pass` generation with the same include-time configuration contract as the other pass generators. Important outputs are the `SIMPLE_IPA_PASS`-typed `pass_data`, generated subclass, and factory. It integrates passes that need IPA scheduling but not the full summary/transform callback set of `ipa_opt_pass_d`. Risk is mostly maintainability: this relies on exact GCC class names and constructors, so GCC API drift lands here first.

## `sources/bpf-next/scripts/gcc-plugins/latent_entropy_plugin.c`
GCC plugin that instruments functions marked `__attribute__((latent_entropy))` and initializes similarly marked globals with pseudo-random compile-time constants. Key symbols are `latent_entropy_decl`, `get_random_const()`, `handle_latent_entropy_attribute()`, `latent_entropy_gate()`, `latent_entropy_execute()`, and the generated GIMPLE pass inserted before `"optimized"`. It depends on GCC tree/GIMPLE construction, GCC callbacks for attributes and unit start, and either `-frandom-seed` or `/dev/urandom`; integration is via `PLUGIN_START_UNIT`, `PLUGIN_REGISTER_GGC_ROOTS`, `PLUGIN_PASS_MANAGER_SETUP`, and `PLUGIN_ATTRIBUTES`. Risks are build-environment sensitivity (`/dev/urandom` open/read are asserted), symbol discovery by raw name `"latent_entropy"`, and many assumptions about integer sizes and CFG shape.

## `sources/bpf-next/scripts/gcc-plugins/randomize_layout_plugin.c`
Structure-layout randomization plugin driven by a 256-bit seed from `randomize_layout_seed.h`. Important pieces are the `randomize_layout` / `no_randomize_layout` / `randomize_considered` / `randomize_performed` attributes, the `shuffle()` pipeline (`full_shuffle()` vs `performance_shuffle()`), `relayout_struct()`, `finish_type()`, `randomize_layout_finish_decl()`, and the `find_bad_casts` GIMPLE pass that diagnoses casts made unsafe by randomized layouts. It integrates through GCC type-finalization and decl-finalization callbacks plus an SSA-adjacent pass after `"ssa"`. Risks are high because this rewrites ABI-relevant field order: the implementation has many heuristics and exemptions (`/uapi/`, special VirtualBox names, flexible arrays, `container_of`, `IS_ERR`), and the visible language gate looks suspicious for excluding C++.

## `sources/bpf-next/scripts/gcc-plugins/stackleak_plugin.c`
Two-pass GCC plugin for stack-depth tracking: a GIMPLE pass inserts `__sanitizer_cov_stack_depth()` calls, and an RTL pass later removes calls from functions that do not need them. Important symbols are `track_frame_size`, `build_for_x86`, `track_function_decl`, `stackleak_instrument_execute()`, `stackleak_cleanup_execute()`, `add_stack_tracking_gcall()/gasm()`, and the pass registrations before `"optimized"` and `"*free_cfg"`. It depends on GCC CFG/GIMPLE/RTL internals, optional `no_caller_saved_registers` support, and x86-specific `current_stack_pointer` conventions for the asm fast path. Main risks are architecture/version sensitivity, pattern-based RTL deletion, and gate logic that excludes specific sections and leaf-function special cases based on kernel-specific assumptions.

## `sources/bpf-next/scripts/gdb/Makefile`
Tiny top-level Kbuild fragment that delegates all GDB helper build work to the `linux` subdirectory via `subdir-y := linux`. Its role is purely integration into the scripts build tree. There is little local risk; behavior is almost entirely determined by the nested Makefile.

## `sources/bpf-next/scripts/gdb/linux/Makefile`
Build logic for the Python GDB helpers. It optionally creates out-of-tree symlinks for `*.py`, and always generates `constants.py` from `constants.py.in` by preprocessing it with the C preprocessor and stripping the C-header prelude with `sed`. This file sits at the build/runtime boundary: generated constants are what make the Python helpers match the target kernel build. Risk is coupling to Kbuild variables and the exact `<!-- end-c-headers -->` marker; if preprocessing output format changes, the generated Python breaks.

## `sources/bpf-next/scripts/gdb/linux/__init__.py`
Package marker for `linux` GDB helper modules. It has no logic and exists to make sibling imports work. There is no operational risk beyond Python package loading.

## `sources/bpf-next/scripts/gdb/linux/bpf.py`
GDB-side BPF inspection helpers: enumerates BPF kallsyms and programs, monitors add/remove events with internal breakpoints, resolves BTF line info, and can synthesize temporary ELF objects for JITed programs so GDB can load symbols. Important symbols are `list_ksyms()`, `list_progs()`, `KsymMonitor`, `ProgMonitor`, `LInfoIter`, and `generate_debug_obj()`. Dependencies are strong: it needs `constants`, `lists`, `radixtree`, `utils`, kernel BPF internals, and an external `as` assembler. Main risks are runtime-environment dependence (`as` may be missing), exact breakpoint symbol names, and fragile assumptions about BTF/JIT metadata layout.

## `sources/bpf-next/scripts/gdb/linux/clk.py`
Implements `lx-clk-summary` and `lx_clk_core_lookup` for clock-tree inspection. Core symbols are `clk_core_for_each_child()`, `LxClkSummary.show_subtree()`, and `LxClkCoreLookup.lookup_hlist()`, with formatting keyed off `LX_CLK_GET_RATE_NOCACHE`. It depends on cached GDB types, hlist iteration from `lists`, and generated config/constants. Risks are mostly structural: it assumes common-clk internals and recursive child traversal without cycle defense.

## `sources/bpf-next/scripts/gdb/linux/config.py`
Adds `lx-configdump`, which reads the embedded compressed kernel config from `kernel_config_data`/`kernel_config_data_end`, decompresses it, and writes it to a file. Dependencies are GDB symbol lookup, `utils.read_memoryview()`, and Python `zlib`. Integration role is user-facing extraction of build config from a live target or crash dump. Risk points are missing `CONFIG_IKCONFIG`, decompression parameter sensitivity, and whole-buffer reads into Python memory.

## `sources/bpf-next/scripts/gdb/linux/constants.py.in`
Template source for generated `linux/constants.py`. It uses C preprocessing to pull numeric constants and `IS_BUILTIN()` results from kernel headers/config into Python bindings like `LX_SB_RDONLY`, `LX_CONFIG_BPF`, and `LX_MAPLE_NODE_MASK`. This file is central integration glue: nearly every Python helper branches on these generated values. Risks are build-coupling and parseability; only constants expressible through the simple `LX_VALUE`/`LX_GDBPARSED`/`LX_CONFIG` macros survive into Python.

## `sources/bpf-next/scripts/gdb/linux/cpus.py`
Per-CPU and current-task helper layer. Important symbols are `per_cpu()`, the cached CPU-mask iterators (`each_online_cpu()` etc.), `get_current_cpu()`, `get_current_task()` for x86/aarch64/riscv, and the exported command/functions `lx-cpus`, `lx_per_cpu`, `lx_per_cpu_ptr`, and `lx_current`. It depends on `utils` for architecture and gdbserver detection and on `tasks` for type resolution. Risks include unsupported architectures/servers, Python 3 integer-division style issues in mask iteration, and cache invalidation that relies on GDB event delivery.

## `sources/bpf-next/scripts/gdb/linux/device.py`
Helpers for enumerating buses, classes, devices, and device subtrees from driver-core lists and klists. Key pieces are `for_each_bus()`, `for_each_class()`, `bus_for_each_device()`, `class_for_each_device()`, `device_for_each_child()`, and the `lx-device-*` commands plus lookup functions. Dependencies are `CachedType`, `container_of`, and generic list iteration. Risks are that this is tightly coupled to driver-core internal layout and assumes the list topology is intact.

## `sources/bpf-next/scripts/gdb/linux/dmesg.py`
Reconstructs kernel log output from the modern `printk_ringbuffer` directly out of target memory. Important symbols are the cached `printk_*`/`prb_*` types and `LxDmesg.invoke()`, which computes field offsets from type metadata and decodes descriptor/data rings manually. It depends on endian-aware readers in `utils` and on the current `printk.c` symbol name and ringbuffer layout. Risk is high version sensitivity: a kernel ringbuffer layout change will silently invalidate the offset math.

## `sources/bpf-next/scripts/gdb/linux/genpd.py`
Prints a summary of generic power domains and their member devices. Important helpers are `kobject_get_path()`, `rtpm_status_str()`, and `LxGenPDSummary.summary_one()`, which walks `gpd_list`, `parent_links`, and `dev_list`. Dependencies are GDB list traversal and the PM-domain structures. Study note: this is a good example of converting linked kernel topology into readable hierarchy without invoking kernel code.

## `sources/bpf-next/scripts/gdb/linux/interrupts.py`
Implements `lx-interruptlist`, recreating `/proc/interrupts` from sparse IRQ data structures plus arch-specific extras. Key logic lives in `show_irq_desc()`, the x86/ARM formatter helpers, and `arch_show_interrupts()`, with config gating through generated constants. Dependencies include `cpus`, `mapletree`, `utils`, and the IRQ descriptor layout. Visible risks: the chained `irqaction` walk appears broken (`if action is not None: break`), so multi-handler printing is suspect, and the unsupported-arch error path references `target_arch` without defining it locally.

## `sources/bpf-next/scripts/gdb/linux/kasan.py`
Single-purpose command that maps a kernel memory address to its KASAN shadow address using `mm.page_ops`. Important pieces are `KasanMemToShadow`, its lazy `page_ops()` initialization, and `kasan_mem_to_shadow()`. It depends on generated config flags and backend-provided `KASAN_SHADOW_SCALE_SHIFT`/`KASAN_SHADOW_OFFSET`. Visible risk is logic correctness: `invoke()` rejects when `CONFIG_KASAN_SW_TAGS` is set because it tests `if not generic or sw_tags`, which does not match the constructor’s enable condition.

## `sources/bpf-next/scripts/gdb/linux/lists.py`
Core list/hlist iteration and validation helpers used by many other modules. Important symbols are `list_for_each()`, `list_for_each_entry()`, `hlist_for_each()`, `hlist_for_each_entry()`, `list_check()`, and `lx-list-check`. Dependencies are only `utils` and cached kernel list types, so this is foundational support code. Risks are low but real: `hlist_for_each()` dereferences `head['first']` without a null precheck, so malformed lists can surface as GDB memory errors.

## `sources/bpf-next/scripts/gdb/linux/mapletree.py`
Partial Maple Tree lookup implementation modeled on the kernel `mas` API/state machine. Important symbols are the `Mas` class, `mte_*` helpers, `mtree_lookup_walk()`, and `mtree_load()`. It depends on `constants` for slot counts/masks and `xarray` for encoded entry detection, and it is used by higher-level helpers like `interrupts.py`. Risks come from scope and fidelity: this is a selective reimplementation aimed at point lookups, not a full maple-tree library, so any kernel encoding change or unhandled node form will break consumers.

## `sources/bpf-next/scripts/gdb/linux/mm.py`
Large architecture-specific memory helper module for x86_64 and arm64. It defines the `page_ops` selector, backend classes with PFN/page/virt/phys conversion logic, sparsemem section validation, KASAN tag handling, and user commands like `lx-pfn_to_page`, `lx-virt_to_phys`, and `lx-pfn_to_kaddr`. Dependencies are extensive: generated config constants, live kernel symbols/registers, and exact `struct mem_section`/`struct page` layouts. Risks are strong config/arch assumptions (`CONFIG_SPARSEMEM_VMEMMAP` only, x86_64/aarch64 only) and duplicated hard-coded address-space formulas that must stay aligned with kernel MM internals.

## `sources/bpf-next/scripts/gdb/linux/modules.py`
Module enumeration and lookup layer. Important functions are `module_list()`, `find_module_by_name()`, `lx_module`, `lx-lsmod`, and `lx-getmod-by-textaddr`; output formatting uses generated constants like `LX_MOD_TEXT`. It depends on `lists`, `utils`, and live module-list symbols. Risk is moderate: section accounting and address membership only inspect the visible module memory arrays, so layout changes or special section types may not be reflected.

## `sources/bpf-next/scripts/gdb/linux/page_owner.py`
Page-owner inspection utilities for systems built with `CONFIG_PAGE_OWNER`. Key logic is `lookup_page_ext()`, `get_page_owner()`, `read_page_owner_by_addr()`, and the full-memory scan in `read_page_owner()`, with optional stack traces delegated to `stackdepot`. It depends on `mm.page_ops`, page-ext metadata, generated flags, and `page_owner_ops["offset"]`. Risks are performance and validity: whole-PFN scans can be expensive, and correctness depends on page-ext layout and the page-owner subsystem being initialized.

## `sources/bpf-next/scripts/gdb/linux/pgtable.py`
Virtual-address translation explainer for x86 page tables. Important pieces are `Cr3`, `PageHierarchyEntry`, bit-decoding helpers like `is_bit_defined_tupled()`, and the `translate-vm` command, which walks page-table levels from `$cr3` and `$cr4`. It depends on raw inferior memory reads and x86 paging bit layouts. Risks are limited scope and some rough edges: the command only supports x86 despite generic naming, and the unsupported-arch branch creates a `GdbError` without raising it.

## `sources/bpf-next/scripts/gdb/linux/proc.py`
Mixed bag of procfs-like commands: `lx-cmdline`, `lx-version`, `lx-iomem`, `lx-ioports`, `lx-mounts`, and `lx-fdtdump`. Important dependencies are `tasks`, `vfs`, `rbtree`, `utils`, and `constants`, with `show_lx_resources()` and `LxMounts.invoke()` doing most of the structural traversal. Integration role is user-facing inspection of boot args, version, resources, namespaces, and FDT content without calling kernel helpers. Risks are mostly layout/version coupling and partial emulation: mount options and paths are reconstructed from available fields only.

## `sources/bpf-next/scripts/gdb/linux/radixtree.py`
Implements xarray/radix-tree lookup and slot iteration helpers used for kernel data structures that still expose radix-tree-like traversal needs. Key symbols are `lookup()`, `for_each_slot()`, `RadixTreeIter`, internal-node encoding helpers, and the exported `lx-radix-tree` / `lx_radix_tree_lookup`. It depends on generated constants and `utils` word-size handling. Study note: this module is a bridge between old radix-tree semantics and current `struct xarray` storage, so encoded-entry handling is the main thing to audit when kernel internals change.

## `sources/bpf-next/scripts/gdb/linux/rbtree.py`
General red-black tree traversal helpers and wrapper GDB functions. Important symbols are `rb_inorder_for_each()`, `rb_first()`, `rb_last()`, `rb_next()`, `rb_prev()`, and the exported `lx_rb_*` functions. Dependencies are minimal, making this another foundational utility module. Risks are subtle logic correctness issues under corrupted trees; `rb_prev()` in particular mixes pointers and dereferences in a way worth testing against live trees.

## `sources/bpf-next/scripts/gdb/linux/slab.py`
SLUB-debug inspection module providing `lx-slabtrace` and `lx-slabinfo`. Important logic includes freelist decoding (`freelist_ptr_decode()`), object indexing, track aggregation in `slabtrace()`, and cache summary computation in `slabinfo()`. It depends on `CONFIG_SLUB_DEBUG`, `mm.page_ops`, `stackdepot`, generated slab flags, and live SLUB metadata. Risks are high on damaged heaps: this code manually walks slab freelists, decodes hardened pointers, and assumes debug metadata placement.

## `sources/bpf-next/scripts/gdb/linux/stackdepot.py`
Utilities for resolving stack depot handles into recorded stack traces. Important symbols are `stack_depot_fetch()`, `stack_depot_print()`, and the `lx-stack_depot_lookup` command, all gated by `CONFIG_STACKDEPOT`. It depends on `union handle_parts`, pool bookkeeping symbols, and `utils` type helpers. Risks are low-level format sensitivity and partial-error behavior: invalid handles print diagnostics and return empty values rather than throwing consistently.

## `sources/bpf-next/scripts/gdb/linux/symbols.py`
Primary symbol-management entrypoint for GDB sessions. It reloads `vmlinux`, scans module object files, loads section-aware module symbols, handles s390 KASLR/vmcore special cases, and optionally tracks BPF JIT symbols using the BPF helper module. Important symbols are `LxSymbols`, `LoadModuleBreakpoint`, `_update_module_files()`, `_section_arguments()`, `load_all_symbols()`, and the BPF add/remove monitor hooks. Risks are broad integration risks: filename matching is heuristic, symbol reload drops and re-adds all symbols, and BPF symbol support relies on temp objects surviving for `remove-symbol-file`.

## `sources/bpf-next/scripts/gdb/linux/tasks.py`
Task/thread enumeration helpers and simple commands. Important pieces are `task_lists()`, `get_task_by_pid()`, `get_thread_info()`, and the exported `lx_task_by_pid`, `lx-ps`, `lx_thread_info`, and `lx_thread_info_by_pid`. Dependencies are `lists` and `utils.container_of` over `init_task`-anchored kernel lists. Risks are modest: correctness assumes the task and thread lists are intact and that the `thread_info` layout heuristic matches the target kernel.

## `sources/bpf-next/scripts/gdb/linux/timerlist.py`
Recreates `/proc/timer_list`-style output for hrtimers and clockevent devices. Important symbols are `ktime_get()`, `print_timer()`, `print_base()`, `print_cpu()`, `print_tickdevice()`, and `pr_cpumask()`, with behavior gated by several timer-related config constants. Dependencies are `cpus`, `rbtree`, `utils`, and exact timer-base/tick-device layouts. Risks are version/layout sensitivity and Python 3 arithmetic issues, especially `pr_cpumask()` using `/` where integer division would be safer.

## `sources/bpf-next/scripts/gdb/linux/utils.py`
Foundational utility module for nearly every other Python helper. Important symbols are `CachedType`, `container_of()`, endian-aware readers, `get_gdbserver_type()`, `qemu_phy_mem_mode()`, `parse_vmcore()`, `get_vmlinux()`, and `pagination_off()`. It integrates target-type caching, raw memory decoding, target probing, and convenience wrappers for GDB quirks. Risks are hidden but important: many modules inherit any bug here, especially around event-driven cache invalidation, integer address parsing from formatted GDB values, and QEMU-specific remote packet usage.

## `sources/bpf-next/scripts/gdb/linux/vfs.py`
Small VFS helper module. `dentry_name()` recursively reconstructs a dentry path, `lx_dentry_name` exposes it as a GDB function, and `lx_i_dentry` returns the first dentry alias for an inode. Dependencies are only `utils` and cached `struct dentry`. Risks are limited to recursion on malformed trees and the fact that inode-to-dentry lookup only returns one alias.

## `sources/bpf-next/scripts/gdb/linux/vmalloc.py`
Implements `lx-vmallocinfo` and a vmalloc-range predicate. Important symbols are `is_vmalloc_addr()` and `LxVmallocInfo.invoke()`, which walks `vmap_nodes[*].busy.head` and prints per-area metadata and flags like `ioremap`, `vmalloc`, and `vmap`. It depends on `mm.page_ops`, generated VM flag constants, and `lists`. Risks are MMU/config sensitivity and incompleteness: it only reports what is reachable through the current `vmap_nodes` busy lists.

## `sources/bpf-next/scripts/gdb/linux/xarray.py`
Very small helper module for XArray entry encoding. Important functions are `xa_is_internal()`, `xa_mk_internal()`, `xa_is_zero()`, and `xa_is_node()`. Its integration role is to hide magic-bit tests used by `mapletree.py` and `radixtree.py`. Risk is direct dependence on current XArray pointer tagging encodings.

## `sources/bpf-next/scripts/gdb/vmlinux-gdb.py`
Loader script for the Linux GDB helper suite. It prepends the helper path to `sys.path`, performs a minimal GDB capability check, rejects reduced debug info, then imports the individual helper modules so their commands/functions register. This is the runtime entrypoint tying together generated `linux.constants` and the rest of the package. Visible risk: the snippet uses `sys` and `gdb` without explicit imports, so it relies on those names being prebound by the execution environment.

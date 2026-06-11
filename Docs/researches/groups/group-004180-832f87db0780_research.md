## `sources/bpf-next/samples/configfs/configfs_sample.c`
- Purpose: sample kernel module demonstrating three `configfs` patterns: attribute-only subsystem (`childless`), subsystem that creates simple child items (`simple_children`/`simple_child`), and subsystem that creates child groups (`group_children`).
- Key symbols: `CONFIGFS_ATTR*` macros generate attribute plumbing; `simple_children_make_item()` and `group_children_make_group()` are the factory hooks; `configfs_example_init()` iterates `example_subsys[]`, initializes `su_group`/`su_mutex`, and registers each subsystem.
- Dependencies/integration: uses `linux/configfs.h` core types (`config_item`, `config_group`, `configfs_subsystem`) plus release callbacks to free dynamically allocated items/groups.
- Risks/study notes: `childless_showme_show()` mutates state on read, which is intentional for demo but surprising; sample omits custom `drop_item()` handling and assumes default teardown is sufficient; good file for mapping `ct_attrs`, `ct_item_ops`, and `ct_group_ops` to visible configfs behavior.

## `sources/bpf-next/samples/connector/Makefile`
- Purpose: kbuild fragment for connector samples.
- Key config: builds kernel module `cn_test.o` under `CONFIG_SAMPLE_CONNECTOR`; builds userspace program `ucon` when the toolchain can link (`CONFIG_CC_CAN_LINK`); adds `usr/include` to userspace compile flags.
- Integration: pairs the kernel-side connector sample with a matching netlink client.

## `sources/bpf-next/samples/connector/cn_test.c`
- Purpose: sample connector kernel module that registers connector callbacks and periodically emits `cn_msg` traffic from a timer.
- Key symbols: `cn_test_id` selects the connector namespace; `cn_test_callback()` logs received messages; `cn_test_timer_func()` allocates a `cn_msg`, fills payload text `"counter = %u"`, and sends via `cn_netlink_send()`.
- Dependencies/integration: depends on Linux connector/netlink infrastructure (`cn_add_callback`, `cn_del_callback`, `cn_netlink_send`, `timer_setup`); intended peer is `ucon.c`.
- Risks/study notes: `nls` is only used by dead `#if 0` code and cleanup, so socket-release paths are mostly vestigial; init increments `cn_test_id.val` to register a second callback and decrements on exit, so teardown order matters; timer continuously reschedules itself every second until `cn_test_fini()`.

## `sources/bpf-next/samples/connector/ucon.c`
- Purpose: userspace connector client that either subscribes and logs connector traffic or stress-sends empty messages to the sample module.
- Key symbols: `netlink_send()` crafts a raw `NLMSG_DONE` packet containing `struct cn_msg`; `CN_TEST_IDX`/`CN_TEST_VAL` must match the kernel module ID; `-s` enables send mode.
- Dependencies/integration: uses PF_NETLINK/`NETLINK_CONNECTOR`, `bind()`, `poll()`, `recv()`, and Linux connector headers; interoperates directly with `cn_test.c`.
- Risks/study notes: binds with `nl_groups = -1`, which subscribes broadly; send path blasts `10 * 1000` messages with minimal validation; output records only header metadata, not payload contents.

## `sources/bpf-next/samples/coresight/Makefile`
- Purpose: builds the CoreSight syscfg sample.
- Key config: `CONFIG_SAMPLE_CORESIGHT_SYSCFG` selects `coresight-cfg-sample.o`; `ccflags-y` adds CoreSight driver headers from `drivers/hwtracing/coresight`.
- Integration: this sample is tightly coupled to internal CoreSight config/syscfg interfaces, not standalone userspace code.

## `sources/bpf-next/samples/coresight/coresight-cfg-sample.c`
- Purpose: sample module that registers an alternate CoreSight configuration set named `autofdo2`.
- Key symbols: `afdo2_ref_names[]` references the `"strobing"` feature; `afdo2_presets` provides four `(window, period)` parameter tuples; `cscfg_sample_init()` calls `cscfg_load_config_sets(sample_cfgs, sample_feats, &mod_owner)`.
- Dependencies/integration: relies on internal CoreSight config loader APIs and module ownership metadata via `struct cscfg_load_owner_info`.
- Risks/study notes: `sample_feats[]` is `NULL`-only, so this sample assumes referenced features already exist elsewhere; useful mainly to study config description layout rather than feature implementation.

## `sources/bpf-next/samples/damon/Kconfig`
- Purpose: Kconfig menu defining three DAMON sample modules.
- Key config: `SAMPLE_DAMON_WSSE` and `SAMPLE_DAMON_PRCL` require `DAMON && DAMON_VADDR`; `SAMPLE_DAMON_MTIER` requires `DAMON && DAMON_PADDR`.
- Integration: drives which objects from `samples/damon/Makefile` are built.
- Risks/study notes: help text reveals intended scenarios and assumptions, including a two-node NUMA topology for `MTIER`; there are minor text typos only.

## `sources/bpf-next/samples/damon/Makefile`
- Purpose: kbuild entries for DAMON samples.
- Key config: conditionally builds `wsse.o`, `prcl.o`, and `mtier.o` from the Kconfig symbols.
- Integration: thin bridge between sample Kconfig options and module objects.

## `sources/bpf-next/samples/damon/mtier.c`
- Purpose: DAMON-based memory-tiering sample that promotes hot pages from node 1 to node 0 and demotes cold pages from node 0 to node 1.
- Key symbols: module params define physical ranges or auto-detection (`detect_node_addresses`, `node*_start_addr/end_addr`) and quota goals (`node0_mem_used_bp`, `node0_mem_free_bp`); `damon_sample_mtier_build_ctx()` constructs each `damon_ctx`, target region, and `damos` migration scheme.
- Dependencies/integration: uses physical-address DAMON ops (`DAMON_OPS_PADDR`), DAMOS migrate actions, quota goals, and young-page filters; maintains two contexts in `ctxs[2]`.
- Risks/study notes: no `module_exit`, so unload cleanup is absent in this sample; `damon_sample_mtier_init()` returns `0` even if start fails after clearing `enabled`, which masks load-time failure; address-range params must match actual NUMA layout if auto-detect is off.

## `sources/bpf-next/samples/damon/prcl.c`
- Purpose: proactive reclamation sample that monitors one process’s virtual address space and pages out cold regions.
- Key symbols: `target_pid` and `enabled` are module parameters; `damon_sample_prcl_start()` creates a VADDR context, attaches a target PID, installs a `DAMOS_PAGEOUT` scheme for zero-access, aged regions, and starts periodic `damon_call()` reporting.
- Dependencies/integration: built around DAMON VADDR ops, `find_get_pid()`, and DAMOS pageout actions.
- Risks/study notes: like `mtier.c`, there is no `module_exit`; `target_pidp` is acquired but never explicitly released in visible code; init returns `0` even if start failed after toggling `enabled`, so load errors can be hidden.

## `sources/bpf-next/samples/damon/wsse.c`
- Purpose: working-set-size estimation sample that periodically sums monitored regions with nonzero access counts.
- Key symbols: `damon_sample_wsse_repeat_call_fn()` computes `wss` from `r->ar.end - r->ar.start`; `damon_sample_wsse_start()` builds a single VADDR target context for `target_pid` and starts a repeating `damon_call()`.
- Dependencies/integration: same DAMON VADDR scaffolding as `prcl.c`, minus any DAMOS action scheme.
- Risks/study notes: no `module_exit`; `target_pidp` is retained without visible release; unlike `prcl.c`, init returns `err`, so startup failure propagates correctly.

## `sources/bpf-next/samples/fanotify/Makefile`
- Purpose: builds the `fs-monitor` userspace sample.
- Key config: always builds `fs-monitor`; adds `usr/include` and `-Wall` to user compile flags.
- Integration: standalone userspace binary demonstrating fanotify filesystem error events.

## `sources/bpf-next/samples/fanotify/fs-monitor.c`
- Purpose: sample monitor for `FAN_FS_ERROR` fanotify events on a filesystem mount.
- Key symbols: compatibility definitions for `FAN_FS_ERROR` and related info structs let it build against older userspace headers; `handle_notifications()` walks `fanotify_event_metadata` and nested info records, decoding error and FID payloads.
- Dependencies/integration: uses `fanotify_init(FAN_CLASS_NOTIF|FAN_REPORT_FID)`, `fanotify_mark(FAN_MARK_FILESYSTEM, FAN_FS_ERROR, ...)`, and raw event parsing.
- Risks/study notes: sample expects exactly `event->mask == FAN_FS_ERROR` and treats anything else as unexpected; `print_fh()` only decodes a couple of file-handle encodings; useful as ABI-study code for variable-length fanotify event records.

## `sources/bpf-next/samples/fprobe/Makefile`
- Purpose: builds the `fprobe_example` kernel sample.
- Key config: `CONFIG_SAMPLE_FPROBE` selects `fprobe_example.o`.
- Integration: pairs with fprobe tracing APIs introduced alongside ftrace-based probing.

## `sources/bpf-next/samples/fprobe/fprobe_example.c`
- Purpose: sample module showing entry/exit tracing of selected functions with `fprobe`.
- Key symbols: module params `symbol`, `nosymbol`, `stackdump`, and `use_trace`; `sample_entry_handler()` and `sample_exit_handler()` log call/return sites and optionally dump a backtrace; init supports wildcard registration, single symbol, or comma-separated symbols.
- Dependencies/integration: uses `register_fprobe()`, `register_fprobe_syms()`, `unregister_fprobe()`, `stack_trace_save()`, and `trace_printk()`/`pr_info()`.
- Risks/study notes: `nhit` counts both entry and exit callbacks; wildcard path defers to filter-based fprobe semantics, while comma-separated mode reparses the mutable `symbol` string; `trace_printk()` path is explicitly debug-only.

## `sources/bpf-next/samples/ftrace/Makefile`
- Purpose: builds multiple ftrace direct-call, multi-target, ops, and trace-array samples.
- Key config: `CONFIG_SAMPLE_FTRACE_DIRECT*`, `CONFIG_SAMPLE_FTRACE_OPS`, and `CONFIG_SAMPLE_TRACE_ARRAY` gate object selection; `CFLAGS_sample-trace-array.o := -I$(src)` ensures the local trace header is found.
- Integration: ties together architecture-specific direct-trampoline demos and trace-array instance usage.

## `sources/bpf-next/samples/ftrace/ftrace-direct-modify.c`
- Purpose: demonstrates `modify_ftrace_direct()` by alternating a direct ftrace trampoline between two handlers on `schedule`.
- Key symbols: arch-specific assembly exports `my_tramp1`/`my_tramp2`; `simple_thread()` toggles `tramps[t]` every 2 seconds; `register_ftrace_direct()` plants the initial direct call.
- Dependencies/integration: depends heavily on per-arch calling convention details and ftrace direct-call API (`register_ftrace_direct`, `modify_ftrace_direct`, `unregister_ftrace_direct`).
- Risks/study notes: correctness is architecture-sensitive because trampolines must preserve exactly the registers/return target ftrace expects; `ftrace_set_filter_ip()` return value is ignored; kthread lifetime controls when trampoline swapping stops.

## `sources/bpf-next/samples/ftrace/ftrace-direct-multi-modify.c`
- Purpose: multi-site version of the direct-call modification sample, instrumenting both `wake_up_process` and `schedule`.
- Key symbols: direct handlers accept `unsigned long ip` to identify which trace site fired; assembly trampolines recover/pass the traced instruction pointer to `my_direct_func1/2`; background thread flips between two trampolines with `modify_ftrace_direct()`.
- Dependencies/integration: same direct ftrace APIs as the previous file, but with two filter IPs applied to one `ftrace_ops`.
- Risks/study notes: per-arch IP recovery logic differs materially, especially on PPC and ARM64; because one trampoline services multiple call sites, tracing output depends on correct IP reconstruction.

## `sources/bpf-next/samples/ftrace/ftrace-direct-multi.c`
- Purpose: sample for `register_ftrace_direct_multi()`-style usage by registering one direct trampoline for two functions.
- Key symbols: `my_direct_func(unsigned long ip)` prints the traced site; `ftrace_direct_multi_init()` filters on `wake_up_process` and `schedule`, then registers one direct trampoline.
- Dependencies/integration: uses direct ftrace plus architecture-specific trampoline assembly to pass the trace-site IP.
- Risks/study notes: minimal sample, but the same ABI sensitivity applies; unlike the modify variants, trampoline choice is fixed for module lifetime.

## `sources/bpf-next/samples/ftrace/ftrace-direct-too.c`
- Purpose: direct ftrace sample for a multi-argument function, targeting `handle_mm_fault`.
- Key symbols: `my_direct_func(struct vm_area_struct *, unsigned long, unsigned int, struct pt_regs *)` mirrors the traced function’s argument registers; assembly trampolines save/restore argument registers before returning to the original control flow.
- Dependencies/integration: shows how direct ftrace can hook a function with richer calling convention requirements.
- Risks/study notes: this is the clearest example of why direct trampolines are arch- and prototype-specific; any register-save mismatch would corrupt the traced call.

## `sources/bpf-next/samples/ftrace/ftrace-direct.c`
- Purpose: simplest direct ftrace example, logging `wake_up_process()` invocations.
- Key symbols: `my_direct_func(struct task_struct *p)` prints task name/PID; init filters on `wake_up_process` and registers a single direct trampoline.
- Dependencies/integration: showcases the minimum direct-ftrace plumbing plus arch assembly wrapper.
- Risks/study notes: handler uses `trace_printk()`, so it is sample/debug oriented; arch trampolines are still the critical implementation detail.

## `sources/bpf-next/samples/ftrace/ftrace-ops.c`
- Purpose: benchmark/demo for ordinary `ftrace_ops` registration overhead under different numbers of ops and flags.
- Key symbols: module params control workload (`nr_function_calls`, `nr_ops_relevant`, `nr_ops_irrelevant`) and flags (`save_regs`, `assist_recursion`, `assist_rcu`, `check_count`, `persist`); `ops_alloc_init()` mass-registers filtered `ftrace_ops`; `tracee_relevant()` is the timed function.
- Dependencies/integration: uses classic `register_ftrace_function()`/`unregister_ftrace_function()` rather than direct trampolines.
- Risks/study notes: `ops_check()` appears buggy because it checks `ops->count` for every iteration instead of `ops[i].count`; `MODULE_PARM_DESC` names for recursion/RCU use misspelled identifiers; init intentionally returns `-EINVAL` when `persist` is false so the benchmark self-cleans instead of staying loaded.

## `sources/bpf-next/samples/ftrace/sample-trace-array.c`
- Purpose: sample module showing kernel-side creation and use of a named ftrace instance (`trace_array`).
- Key symbols: `trace_array_get_by_name("sample-instance", "sched,timer,kprobes")` creates/gets an instance; `trace_array_printk()` and `trace_sample_event()` write into that instance; a timer/work item later disables the custom event.
- Dependencies/integration: depends on the generated tracepoint from `sample-trace-array.h`, workqueues, timers, and trace-array APIs.
- Risks/study notes: reference management is split between `trace_array_put()` in the worker thread and `trace_array_destroy()` on module exit; sample assumes thread start succeeds quickly enough that timer/work ordering is sane.

## `sources/bpf-next/samples/ftrace/sample-trace-array.h`
- Purpose: tracepoint definition header for the sample trace-array module.
- Key symbols: `TRACE_SYSTEM sample-subsystem`, `TRACE_EVENT(sample_event, ...)`, and `TRACE_INCLUDE_FILE sample-trace-array` drive code generation for the `sample_event` tracepoint.
- Dependencies/integration: consumed by `sample-trace-array.c` with `CREATE_TRACE_POINTS` defined there; ends with `<trace/define_trace.h>` as required by tracepoint generation.
- Risks/study notes: this file demonstrates the unusual multi-read include pattern required by trace events; field layout and `TP_printk` define the user-visible trace format.

## `sources/bpf-next/samples/hid/Makefile`
- Purpose: substantial build pipeline for HID BPF samples and their userspace loaders.
- Key config: builds userspace programs `hid_mouse` and `hid_surface_dial`; bootstraps local `libbpf` and `bpftool`; generates `vmlinux.h`, `.bpf.o`, linked BPF objects, and skeleton headers; probes LLVM/BTF capabilities and adjusts flags.
- Dependencies/integration: tightly couples kernel sample headers, `tools/lib/bpf`, `bpftool`, Clang/LLVM, and kernel `vmlinux` BTF.
- Risks/study notes: this is ABI/tooling-heavy; the custom `.c -> .o` BPF compilation pipeline uses LLVM IR round-tripping and optional DWARF-to-BTF conversion, which is useful for studying nonstandard BPF sample builds.

## `sources/bpf-next/samples/hid/hid_bpf_helpers.h`
- Purpose: declares HID-specific BPF kfunc helpers exported to HID-BPF programs.
- Key symbols: `hid_bpf_get_data`, `hid_bpf_attach_prog`, `hid_bpf_allocate_context`, `hid_bpf_release_context`, and `hid_bpf_hw_request`, all marked `__ksym`.
- Dependencies/integration: included by `.bpf.c` programs to call HID subsystem kfuncs from BPF.
- Risks/study notes: purely an ABI header; semantics such as buffer-size verification are enforced by the kernel helper implementations, not visible here.

## `sources/bpf-next/samples/hid/hid_mouse.bpf.c`
- Purpose: HID-BPF program that inverts X/Y motion and swaps X/Y usage entries in a mouse report descriptor.
- Key symbols: `hid_y_event()` and `hid_x_event()` mutate incoming report bytes; `hid_rdesc_fixup()` edits descriptor bytes 39 and 41; `.struct_ops.link` object `mouse_invert` binds both hooks.
- Dependencies/integration: uses HID BPF struct-ops sections and `hid_bpf_get_data()` to access mutable HID buffers; userspace loader is `hid_mouse.c`.
- Risks/study notes: byte offsets are device-specific and intentionally brittle; the program logs entire 9-byte reports with `bpf_printk`, which is useful for study but noisy in production.

## `sources/bpf-next/samples/hid/hid_mouse.c`
- Purpose: generic userspace loader/attacher for the mouse HID-BPF sample.
- Key symbols: `get_hid_id()` extracts the HID ID from a sysfs device path by reading `uevent` and parsing the basename suffix; `hid_mouse__open/load/destroy` come from the generated skeleton; struct-ops attach uses `bpf_map__attach_struct_ops()`.
- Dependencies/integration: depends on libbpf skeleton output from `hid_mouse.bpf.c` and on the sysfs HID device layout.
- Risks/study notes: `basename((char *)path)` mutates/aliases the input string and assumes a specific device-name format; there is no explicit link destroy, so cleanup relies on skeleton destruction and process exit.

## `sources/bpf-next/samples/hid/hid_surface_dial.bpf.c`
- Purpose: HID-BPF program that transforms a Microsoft Surface Dial into a mouse-like device and exposes a BPF “syscall” entry for haptic configuration.
- Key symbols: `hid_event()` zeroes touch/X/Y fields in reports; `hid_rdesc_fixup()` rewrites descriptor usages and resolution/physical fields; global BPF data vars `resolution` and `physical` are set from userspace; `set_haptic()` allocates a HID context and issues GET/SET feature requests.
- Dependencies/integration: uses HID BPF struct-ops, HID kfunc helpers, and a BPF `SEC("syscall")` program invoked from userspace via test-run.
- Risks/study notes: descriptor byte offsets are hardcoded and device-specific; `haptic_data` is global mutable state inside the BPF program; behavior toggles based on whether reported resolution equals `3600`.

## `sources/bpf-next/samples/hid/hid_surface_dial.c`
- Purpose: userspace loader/controller for the Surface Dial HID-BPF program, including optional resolution selection and post-attach haptic setup.
- Key symbols: `-r` sets `resolution`; loader populates `skel->data->resolution` and `physical`; `set_haptic()` runs the BPF `SEC("syscall")` program with `bpf_prog_test_run_opts`.
- Dependencies/integration: relies on generated skeleton APIs and the HID sysfs path parsing approach shared with `hid_mouse.c`.
- Risks/study notes: `physical = resolution / 72` is integer-truncated; like the mouse loader, HID ID extraction assumes a specific basename format and does little validation.

## `sources/bpf-next/samples/hidraw/Makefile`
- Purpose: builds the `hid-example` userspace sample.
- Key config: always builds `hid-example`; includes `usr/include`.
- Integration: simple userspace demonstration of the hidraw ioctl/read/write API.

## `sources/bpf-next/samples/hidraw/hid-example.c`
- Purpose: example userspace client for `/dev/hidraw*` devices that dumps descriptors/info and exercises feature/report I/O.
- Key symbols: compatibility fallback for `HIDIOCSFEATURE`/`HIDIOCGFEATURE`; sequence of ioctls for descriptor size/content, raw name/phys/info, feature set/get, then `write()` and `read()`.
- Dependencies/integration: depends on `linux/hidraw.h`, `linux/input.h`, and raw device access.
- Risks/study notes: uses a hardcoded default device path and sample feature/report numbers; `bus_str()` includes dead `break` statements after `return`, but behavior is clear.

## `sources/bpf-next/samples/hung_task/Makefile`
- Purpose: builds the hung-task testing module.
- Key config: `CONFIG_SAMPLE_HUNG_TASK` selects `hung_task_tests.o`.
- Integration: module exposes debugfs files that deliberately create lock-induced long sleeps.

## `sources/bpf-next/samples/hung_task/hung_task_tests.c`
- Purpose: debugfs-based sample for provoking hung-task reports under mutex, semaphore, and rwsem contention.
- Key symbols: one debugfs file per lock scenario (`mutex`, `semaphore`, `rw_semaphore_read`, `rw_semaphore_write`); each `.read` handler acquires a lock, sleeps for `256` seconds, then returns `dummy_string`.
- Dependencies/integration: uses `debugfs_create_dir/file`, `simple_read_from_buffer`, and core locking primitives.
- Risks/study notes: intentionally dangerous; concurrent readers can freeze or panic a test system; the mutex path uses `guard(mutex)(&dummy_mutex)`, which is a newer scope-based locking pattern worth noting.

## `sources/bpf-next/samples/hw_breakpoint/Makefile`
- Purpose: builds the hardware-breakpoint sample.
- Key config: `CONFIG_SAMPLE_HW_BREAKPOINT` selects `data_breakpoint.o`.
- Integration: sample demonstrates perf/hw_breakpoint APIs against a named kernel symbol.

## `sources/bpf-next/samples/hw_breakpoint/data_breakpoint.c`
- Purpose: module that installs a wide hardware write breakpoint on a chosen kernel symbol and dumps a stack on writes.
- Key symbols: module param `ksym`; `hw_break_module_init()` resolves the symbol with `__symbol_get()`, fills `perf_event_attr` via `hw_breakpoint_init()`, and calls `register_wide_hw_breakpoint()`.
- Dependencies/integration: built on perf event and hw breakpoint infrastructure; breakpoint handler receives `perf_event`, `perf_sample_data`, and `pt_regs`.
- Risks/study notes: hardcodes `HW_BREAKPOINT_LEN_4`, so it assumes a 4-byte watched object; monitoring a symbol with incompatible size/alignment would be misleading.

## `sources/bpf-next/samples/kdb/Makefile`
- Purpose: builds the KDB sample module.
- Key config: `CONFIG_SAMPLE_KDB` selects `kdb_hello.o`.
- Integration: dynamic debugger command registration sample.

## `sources/bpf-next/samples/kdb/kdb_hello.c`
- Purpose: sample module that registers a `hello` command with KDB.
- Key symbols: `kdb_hello_cmd()` implements the command; `hello_cmd` provides `.name`, `.func`, `.usage`, and `.help`; init/exit call `kdb_register()`/`kdb_unregister()`.
- Dependencies/integration: depends on in-kernel KDB support.
- Risks/study notes: argument handling looks wrong: it rejects `argc > 1`, then if `argc` is nonzero it prints `argv[1]`, so the sample appears to mix up KDB’s `argc` convention and could index past the end.

## `sources/bpf-next/samples/kfifo/Makefile`
- Purpose: builds four kfifo demonstration modules.
- Key config: `CONFIG_SAMPLE_KFIFO` selects `bytestream-example.o`, `dma-example.o`, `inttype-example.o`, and `record-example.o`.
- Integration: each file exercises a different `kfifo` usage pattern.

## `sources/bpf-next/samples/kfifo/bytestream-example.c`
- Purpose: byte-stream `kfifo` sample with both self-test logic and procfs read/write access.
- Key symbols: optionally dynamic or static FIFO storage (`DYNAMIC`); `testfunc()` exercises `kfifo_in/out`, `kfifo_put/get`, `kfifo_skip`, `kfifo_peek`, and validates against `expected_result`; proc handlers use `kfifo_from_user()`/`kfifo_to_user()`.
- Dependencies/integration: procfs-facing sample backed by `kfifo` and mutexes.
- Risks/study notes: read and write paths use separate mutexes rather than a single FIFO lock, which is fine for demo but not a full concurrency design; self-test runs at module init and aborts the load on mismatch.

## `sources/bpf-next/samples/kfifo/dma-example.c`
- Purpose: demonstrates `kfifo` DMA scatterlist preparation and completion helpers.
- Key symbols: `kfifo_dma_in_prepare()/finish()` and `kfifo_dma_out_prepare()/finish()` build/update SG lists around FIFO free/data regions; the sample prints SG layout and fakes zero-byte receive / five-byte transmit completion.
- Dependencies/integration: uses `scatterlist` and DMA-facing kfifo APIs rather than procfs or user I/O.
- Risks/study notes: comments explain the ring-wrap SG split clearly; actual DMA submission is omitted, so this is API-shape documentation more than an end-to-end device example.

## `sources/bpf-next/samples/kfifo/inttype-example.c`
- Purpose: typed-`int` kfifo sample, structurally similar to the byte-stream version.
- Key symbols: static `DEFINE_KFIFO(test, int, FIFO_SIZE)` or dynamic pointer variant; `testfunc()` validates FIFO order against `expected_result`; procfs handlers again use `kfifo_from_user()`/`kfifo_to_user()`.
- Dependencies/integration: shows typed FIFO macros instead of raw-byte storage.
- Risks/study notes: procfs user I/O for an `int` FIFO relies on raw binary element transfer, not text conversion; concurrency caveats match the byte-stream example.

## `sources/bpf-next/samples/kfifo/record-example.c`
- Purpose: variable-length record FIFO sample using `STRUCT_KFIFO_REC_1` / `kfifo_rec_ptr_1`.
- Key symbols: `testfunc()` enqueues `"hello"` and a sequence of increasing-length strings, uses `kfifo_peek_len()`, `kfifo_out_peek()`, `kfifo_skip()`, and validates FIFO record order against `expected_result[]`.
- Dependencies/integration: procfs read/write exposure mirrors the other kfifo samples, but FIFO semantics are record-oriented.
- Risks/study notes: sample is valuable for understanding the record-prefix variants and their 1-byte length limit; as with the other proc samples, it exposes raw FIFO contents rather than a structured text protocol.

## `sources/bpf-next/samples/kmemleak/Makefile`
- Purpose: builds the kmemleak test module.
- Key config: `CONFIG_SAMPLE_KMEMLEAK` selects `kmemleak-test.o`.
- Integration: module intentionally leaks objects so kmemleak can report them.

## `sources/bpf-next/samples/kmemleak/kmemleak-test.c`
- Purpose: deliberately leaks varied allocations to exercise kmemleak detection, while keeping some objects reachable until module removal.
- Key symbols: orphaned `kmalloc`, `vmalloc`, optional `files_cachep`, per-CPU allocations, and `__alloc_percpu`; `test_list` keeps ten `test_node` objects referenced until exit.
- Dependencies/integration: depends on kmemleak being enabled in the kernel; module exit only detaches list nodes, intentionally not freeing them.
- Risks/study notes: output prints raw kernel pointers with `%px`; good sample for understanding which allocations kmemleak should or should not flag over module lifetime.

## `sources/bpf-next/samples/kobject/Makefile`
- Purpose: builds two sysfs object-model samples.
- Key config: `CONFIG_SAMPLE_KOBJECT` selects `kobject-example.o` and `kset-example.o`.
- Integration: one file demonstrates a simple `kobject`; the other demonstrates `kset` + custom `ktype`.

## `sources/bpf-next/samples/kobject/kobject-example.c`
- Purpose: minimal sysfs sample that creates `/sys/kernel/kobject_example` with three integer attributes.
- Key symbols: `foo_show/store`, shared `b_show/store`, `attrs[]`, and `attr_group`; init uses `kobject_create_and_add()` under `kernel_kobj`, then `sysfs_create_group()`.
- Dependencies/integration: relies on the simple `kobj_attribute` interface instead of custom `ktype`.
- Risks/study notes: good baseline for plain sysfs attributes; `b_show/store` dispatch by attribute name string, which is simple but less type-safe than separate handlers.

## `sources/bpf-next/samples/kobject/kset-example.c`
- Purpose: richer sysfs sample showing custom object type (`foo_obj`), custom attributes, default groups, and membership in a `kset`.
- Key symbols: `struct foo_obj`, `struct foo_attribute`, `foo_sysfs_ops`, `foo_ktype`, `create_foo_obj()`, and `foo_default_attrs_is_visible()` which hides the attribute matching each object’s own name.
- Dependencies/integration: uses `kset_create_and_add()`, `kobject_init_and_add()`, and manual `kobject_uevent(KOBJ_ADD)` for each created object.
- Risks/study notes: this file is the better study target for kobject lifetime and `release()` semantics; cleanup follows `kobject_put()` and relies on the `foo_release()` callback to free memory.

## `sources/bpf-next/samples/kprobes/Makefile`
- Purpose: builds entry and return kprobe samples.
- Key config: `CONFIG_SAMPLE_KPROBES` selects `kprobe_example.o`; `CONFIG_SAMPLE_KRETPROBES` selects `kretprobe_example.o`.
- Integration: samples pair with the tracing docs noted in comments.

## `sources/bpf-next/samples/kprobes/kprobe_example.c`
- Purpose: sample module showing a plain `kprobe` on a named function, defaulting to `kernel_clone`.
- Key symbols: module param `symbol`; static `struct kprobe kp`; `handler_pre()` and `handler_post()` print architecture-specific register state before/after the probed instruction.
- Dependencies/integration: uses `register_kprobe()`/`unregister_kprobe()` and per-arch `pt_regs` layouts.
- Risks/study notes: the sample is architecture-conditional and only prints fields present on each supported arch; good for studying how `pt_regs` naming varies across architectures.

## `sources/bpf-next/samples/kprobes/kretprobe_example.c`
- Purpose: return-probe sample that measures a function’s execution time and return value.
- Key symbols: module param `func`; per-instance `struct my_data { ktime_t entry_stamp; }`; `entry_handler()` timestamps non-kernel-thread calls; `ret_handler()` uses `regs_return_value(regs)` and `ktime_to_ns()`.
- Dependencies/integration: uses `struct kretprobe`, `register_kretprobe()`, and `NOKPROBE_SYMBOL` annotations on handlers.
- Risks/study notes: `maxactive = 20` caps concurrent instances, and `nmissed` is reported on unload; duration can be zero on coarse clocks, as the comment notes.

## `sources/bpf-next/samples/landlock/Makefile`
- Purpose: build wrapper for the `sandboxer` userspace sample.
- Key config: `userprogs-always-y := sandboxer`, includes `usr/include`, and forwards `all`/`clean` back to the top-level kernel build.
- Integration: standalone userspace tool built via the samples framework.

## `sources/bpf-next/samples/landlock/sandboxer.c`
- Purpose: userspace launcher that builds a Landlock ruleset from environment variables, applies it to itself, and `execvpe()`s a target command.
- Key symbols: syscall fallbacks for `landlock_create_ruleset/add_rule/restrict_self`; env-driven policy names `LL_FS_RO`, `LL_FS_RW`, `LL_TCP_BIND`, `LL_TCP_CONNECT`, `LL_SCOPED`, `LL_FORCE_LOG`; `populate_ruleset_fs()` and `populate_ruleset_net()` add path and port rules; ABI downgrading logic trims unsupported access bits from `ruleset_attr`.
- Dependencies/integration: depends on `linux/landlock.h`, `prctl(PR_SET_NO_NEW_PRIVS)`, and the running kernel’s supported Landlock ABI.
- Risks/study notes: environment variables are mandatory for filesystem policy and then unset to avoid leaking to the sandboxed process; the ABI-switch block is central study material because it documents progressive feature addition through ABI 9.

## `sources/bpf-next/samples/livepatch/Makefile`
- Purpose: builds the livepatch demo modules.
- Key config: `CONFIG_SAMPLE_LIVEPATCH` selects sample patch modules, support modules, and shadow-variable demos.
- Integration: files in this directory are intended to be loaded in specific combinations described in their comments.

## `sources/bpf-next/samples/livepatch/livepatch-callbacks-busymod.c`
- Purpose: support module whose delayed work can stay busy long enough to demonstrate stalled livepatch transitions/callback timing.
- Key symbols: module param `sleep_secs`; `busymod_work_func()` sleeps then logs exit; init schedules delayed work immediately; exit cancels it synchronously.
- Dependencies/integration: target module for `livepatch-callbacks-demo.c`, specifically patching `busymod_work_func`.
- Risks/study notes: behavior is deliberately simple so livepatch state transitions are easy to observe in logs.

## `sources/bpf-next/samples/livepatch/livepatch-callbacks-demo.c`
- Purpose: livepatch module demonstrating object-level pre/post patch and unpatch callbacks for vmlinux and module targets.
- Key symbols: module param `pre_patch_ret`; `callback_info()` prints whether the object is `vmlinux` or a module and its module state; `objs[]` defines callback-bearing targets, and patches `busymod_work_func` with `patched_work_func`.
- Dependencies/integration: uses `struct klp_patch`, `klp_object`, `klp_func`, and `klp_enable_patch()`; intended to be exercised alongside the support modules.
- Risks/study notes: `pre_patch_ret` can intentionally block a target module from loading/patching; this file is a good study reference for livepatch object callbacks without much function-replacement complexity.

## `sources/bpf-next/samples/livepatch/livepatch-callbacks-mod.c`
- Purpose: trivial support module for the callback livepatch demo.
- Key symbols: only init/exit logging.
- Dependencies/integration: serves as a patch target named `"livepatch_callbacks_mod"` in `livepatch-callbacks-demo.c`.
- Risks/study notes: intentionally minimal; its value is purely in livepatch object lifecycle observation.

## `sources/bpf-next/samples/livepatch/livepatch-sample.c`
- Purpose: basic livepatch example that replaces `cmdline_proc_show` output.
- Key symbols: replacement function `livepatch_cmdline_proc_show()` prints `"this has been live patched"`; `funcs[]` maps old to new; `patch` is enabled in init with `klp_enable_patch()`.
- Dependencies/integration: vmlinux-only livepatch using the standard `klp_patch` descriptor.
- Risks/study notes: simplest file here for understanding livepatch descriptor structure and sysfs enable/disable flow.

## `sources/bpf-next/samples/livepatch/livepatch-shadow-fix1.c`
- Purpose: first livepatch fix for `livepatch-shadow-mod`, using shadow variables to remember and free previously leaked allocations.
- Key symbols: shadow ID `SV_LEAK`; `shadow_leak_ctor()` stores the leaked pointer inside shadow storage; patched `livepatch_fix1_dummy_alloc()` allocates both dummy and leak, then binds the leak pointer via `klp_shadow_alloc()`; patched `livepatch_fix1_dummy_free()` retrieves and frees the shadowed leak.
- Dependencies/integration: targets module `"livepatch_shadow_mod"` and uses the livepatch shadow-variable API.
- Risks/study notes: exit calls `klp_shadow_free_all(SV_LEAK, ...)`, which is important for residual in-flight objects; this file demonstrates “extending” an existing structure without changing its definition.

## `sources/bpf-next/samples/livepatch/livepatch-shadow-fix2.c`
- Purpose: second livepatch layer that adds per-object check counters via shadow variables and incorporates the leak fix behavior.
- Key symbols: `SV_COUNTER`; patched `livepatch_fix2_dummy_check()` lazily allocates/increments a counter with `klp_shadow_get_or_alloc()`; patched `livepatch_fix2_dummy_free()` frees both leak and counter shadows and logs the final counter.
- Dependencies/integration: also targets `"livepatch_shadow_mod"` and composes conceptually on top of fix1.
- Risks/study notes: this is the best sample for shadow variables attached to already-live objects; counter allocation uses `GFP_NOWAIT`, so missed counter creation is tolerated.

## `sources/bpf-next/samples/livepatch/livepatch-shadow-mod.c`
- Purpose: intentionally buggy module that leaks memory from periodically allocated `dummy` objects, to be corrected/enhanced by the shadow livepatches.
- Key symbols: `dummy_alloc()` allocates a `dummy` plus a leaked `int *leak` that is never stored; delayed works `alloc_dwork` and `cleanup_dwork` periodically allocate and reap expired dummies from `dummy_list`; `dummy_check()` tests expiration.
- Dependencies/integration: target of `livepatch-shadow-fix1.c` and `livepatch-shadow-fix2.c`.
- Risks/study notes: comments accurately describe the bug surface; the key study value is that `dummy` layout is unchanged while livepatches add associated metadata externally.

## `sources/bpf-next/samples/mei/Makefile`
- Purpose: builds the Intel MEI AMT version sample.
- Key config: always builds `mei-amt-version`; includes `usr/include`.
- Integration: standalone userspace client for `/dev/mei0`.

## `sources/bpf-next/samples/mei/mei-amt-version.c`
- Purpose: userspace client that connects to the Intel AMT host interface over MEI and requests code-version information.
- Key symbols: low-level `struct mei` plus `mei_init/send/recv`; AMT protocol structs (`amt_host_if_msg_header`, `amt_host_if_resp_header`, `amt_code_versions`); `amt_host_if_call()` sends `CODE_VERSION_REQ` and validates the reply; `amt_get_code_versions()` copies and prints version strings.
- Dependencies/integration: depends on `linux/mei.h`, `IOCTL_MEI_CONNECT_CLIENT`, and AMT GUID `MEI_IAMTHIF`.
- Risks/study notes: `mei_recv_msg()` computes `tv.tv_usec = (timeout % 1000) * 1000000`, which looks off by a factor of 1000 for millisecond conversion; response validation is strict about lengths, command IDs, and string termination, making this a good protocol-study sample.

## `sources/bpf-next/samples/nitro_enclaves/Makefile`
- Purpose: standalone Makefile for the Nitro Enclaves ioctl sample.
- Key config: compiles `ne_ioctl_sample.c` with `-Wall` and links `-lpthread`; `clean` removes the binary.
- Integration: unlike kbuild samples, this is a direct userspace build.

## `sources/bpf-next/samples/nitro_enclaves/ne_ioctl_sample.c`
- Purpose: end-to-end userspace sample for creating, provisioning, starting, and monitoring a Nitro Enclave VM via `/dev/nitro_enclaves`.
- Key symbols: `ne_create_vm`, `ne_alloc_user_mem_region`, `ne_load_enclave_image`, `ne_set_user_mem_region`, `ne_add_vcpu`, `ne_start_enclave`, and `ne_start_enclave_check_booted`; heartbeat logic uses AF_VSOCK CID 3/port 9000 to verify boot.
- Dependencies/integration: depends on `linux/nitro_enclaves.h`, hugepage-backed `mmap()`, enclave ioctls, `poll()`, `pthread`, and vsock APIs.
- Risks/study notes: assumes fixed topology defaults (`2` vCPUs, `256` regions of `2 MiB`); image loading uses GNU-style `void *` pointer arithmetic on mapped userspace addresses; the file is valuable as an ioctl-state-machine reference because it handles many explicit driver error codes.

## `sources/bpf-next/samples/pfsm/Makefile`
- Purpose: builds the PFSM wakeup userspace sample.
- Key config: always builds `pfsm-wakeup`; includes `usr/include`.
- Integration: simple userspace tool for TPS6594 PFSM and RTC coordination.

## `sources/bpf-next/samples/pfsm/pfsm-wakeup.c`
- Purpose: sample application that arms three PMIC PFSM devices into retention state, sets an RTC alarm, and lets the alarm drive wakeup/state transition.
- Key symbols: hardcoded device nodes `RTC_A`, `PMIC_A/B/C`; `RTC_RD_TIME`, `RTC_ALM_SET`, and `RTC_AIE_ON/OFF`; `PMIC_SET_RETENTION_STATE` and `PMIC_SET_ACTIVE_STATE`.
- Dependencies/integration: depends on `linux/rtc.h` and `linux/tps6594_pfsm.h`, plus a platform with those device nodes.
- Risks/study notes: configuration is platform-specific and hardcoded; time rollover handling only adjusts seconds/minutes/hours, not day/month/year.

## `sources/bpf-next/samples/pidfd/Makefile`
- Purpose: builds the `pidfd-metadata` userspace sample.
- Key config: `usertprogs-always-y += pidfd-metadata`; includes `usr/include`.
- Integration: userspace demonstration of `CLONE_PIDFD` and pidfd-backed `/proc` metadata access.

## `sources/bpf-next/samples/pidfd/pidfd-metadata.c`
- Purpose: sample showing how a pidfd can stabilize access to `/proc/<pid>` metadata and validate that the PID has not been recycled.
- Key symbols: `pidfd_clone()` uses `clone(..., CLONE_PIDFD, ..., pidfd)`; `sys_pidfd_send_signal()` wraps the syscall; `pidfd_metadata_fd()` opens `/proc/<pid>` and then probes liveness with signal `0` via pidfd before using `openat(procfd, "status", ...)`.
- Dependencies/integration: depends on pidfd support, clone semantics, and `/proc` layout.
- Risks/study notes: stack allocation for `clone()` is tiny and local-array-based, acceptable for the trivial child but not generalizable; sample closes the pidfd once `/proc` validation is complete, so it demonstrates the pattern rather than long-term pidfd ownership.

## `sources/bpf-next/samples/pktgen/functions.sh`
- Purpose: shared shell helpers for pktgen sample scripts.
- Key symbols: logging helpers (`err`, `warn`, `info`), pktgen control wrappers (`pg_ctrl`, `pg_thread`, `pg_set`, `proc_cmd`), privilege helper `root_check_run_with_sudo`, NUMA/IRQ discovery helpers, and IP/port parsing/validation helpers for IPv4/IPv6.
- Dependencies/integration: all higher-level pktgen scripts source this file; assumes `/proc/net/pktgen` ABI and Bash 3+ features.
- Risks/study notes: `set -o errexit` means helper failures terminate scripts aggressively; `proc_cmd()` parses pktgen result text and reports non-`OK` outcomes, which is central to understanding the surrounding scripts’ control flow.

## `sources/bpf-next/samples/pktgen/parameters.sh`
- Purpose: shared command-line parsing and default setup for pktgen scripts.
- Key symbols: `getopts` exports environment variables like `DEV`, `PKT_SIZE`, `DEST_IP`, `THREADS`, `BURST`, `IP6`, `APPEND`, `UDP_CSUM`; post-parse defaults set packet size, thread bounds, and load `pktgen` if `/proc/net/pktgen` is absent.
- Dependencies/integration: sourced after `functions.sh`; consumers rely on exported vars such as `F_THREAD`, `L_THREAD`, and validated destination settings.
- Risks/study notes: this script mutates global shell state heavily by design; `DEST_IP`/`DST_MAC` are warned, not required, because individual benchmark scripts may fill defaults later.

## `sources/bpf-next/samples/pktgen/pktgen_bench_xmit_mode_netif_receive.sh`
- Purpose: pktgen benchmark script that injects packets into the RX path using `xmit_mode netif_receive`, primarily for ingress-path measurement.
- Key symbols: sources `functions.sh` and `parameters.sh`; sets defaults like invalid `DST_MAC`, burst `1024`, and large `COUNT`; per-thread loop configures pktgen device instances and writes `xmit_mode netif_receive`.
- Dependencies/integration: uses pktgen procfs control wrappers and the shared parameter/IP parsing helpers.
- Risks/study notes: invalid destination MAC/IP are intentional to drop traffic after ingress handling; script resets pktgen state unless append mode is set and prints per-device `Result:` blocks after `pg_ctrl "start"`.

## `sources/bpf-next/samples/pktgen/pktgen_bench_xmit_mode_queue_xmit.sh`
- Purpose: pktgen benchmark script for measuring the egress qdisc path via `xmit_mode queue_xmit`.
- Key symbols: nearly the same setup flow as the RX-path script, but forbids `BURST` and sets `xmit_mode queue_xmit` for each configured device instance.
- Dependencies/integration: same shared shell helpers and pktgen procfs ABI.
- Risks/study notes: the no-burst check is important because queue_xmit mode does not support it; otherwise this is the clearest comparison point against the `netif_receive` benchmark.

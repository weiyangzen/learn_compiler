## `sources/bpf-next/tools/verification/rvgen/rvgen/ltl2ba.py`
Parses a small LTL language with PLY and builds a Büchi automaton graph for rvgen. Important pieces are `ASTNode`/`GraphNode`, operator classes (`AndOp`, `UntilOp`, `NextOp`, etc.), `parse_ltl()`, and `create_graph()`, which normalize formulas, inline `RULE` subexpressions, and derive node labels/outgoing edges. Dependencies are `ply.lex`, `ply.yacc`, and local `AutomataError`; key risks are right-associative parsing due to `binop : opd ... ltl`, extensive in-place AST mutation, and mutable/hashable nodes living in sets.

## `sources/bpf-next/tools/verification/rvgen/rvgen/ltl2k.py`
Generates kernel C monitor code from the Büchi automaton built by `ltl2ba`, as a `generator.Monitor` subclass for `per_task` LTL monitors. Important symbols are `break_long_line()`, `build_condition_string()`, `abbreviate_atoms()`, and the `_fill_*` methods that emit enums, atom fetch code, start-state logic, and transition logic. It depends on `Path`, local `generator`, `ltl2ba`, and `AutomataError`; notable risks are placeholder/manual tracepoint stubs, approximate line wrapping, and a visible typo in `fill_tracepoint_detach_helper()` (`handle_sample_event` vs `handle_example_event`).

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/Kconfig`
Kconfig template for generated RV monitors. It injects monitor-specific dependency/select placeholders (`%%MONITOR_DEPS%%`, `%%MONITOR_CLASS_TYPE%%`) and defines the user-visible bool option. Study note: this is build-time plumbing, not runtime logic.

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/container/Kconfig`
Minimal Kconfig template for “container” monitors. It omits monitor-class `select` logic present in the main template, so integration is simpler but less specialized.

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/container/main.c`
Kernel module skeleton that registers an `rv_monitor` with static metadata only. Important symbols are `rv_%%MODEL_NAME%%`, `register_%%MODEL_NAME%%()`, and `unregister_%%MODEL_NAME%%()`. It depends on `linux/rv.h` and the generated header; risk is that `.enable/.disable/.reset` are all `NULL`, so this is only a registration wrapper.

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/container/main.h`
Tiny declaration header exporting `extern struct rv_monitor rv_%%MODEL_NAME%%;`. Its role is just cross-file linkage for generated modules.

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/dot2k/main.c`
Template for generated runtime-verification monitors with tracepoint instrumentation. The generated/self-contained logic is separated from the manual instrumentation area through placeholders like `%%TRACEPOINT_HANDLERS_SKEL%%`, `%%TRACEPOINT_ATTACH%%`, and `%%TRACEPOINT_DETACH%%`; it also wires in `da_monitor_init()`/`da_monitor_destroy()`. Risks are the intentionally incomplete placeholders and the need to correctly map kernel events to model events.

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/dot2k/trace.h`
`rv_trace.h` snippet template for a monitor’s event/error tracepoints. Integration is conditional on `CONFIG_RV_MON_%%MODEL_NAME_UP%%`, so it is build-gated and safe to include globally.

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/dot2k/trace_hybrid.h`
Variant of the trace snippet that adds `error_env_%%MODEL_NAME%%` in addition to event/error tracepoints. Its role is to support hybrid monitors that distinguish environmental errors.

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/ltl2k/main.c`
LTL-monitor module template that connects generated Büchi logic to the generic `ltl_monitor` runtime. Important hooks are `ltl_atoms_fetch()`, `ltl_atoms_init()`, `enable_%%MODEL_NAME%%()`, and `disable_%%MODEL_NAME%%()`, with placeholders for instrumentation and initial atom values. Risks are the manual TODOs/placeholders and the fact that correctness depends on atom updates matching the generated automaton.

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/ltl2k/trace.h`
Tracepoint snippet for LTL monitors. The event tracepoint carries `task`, `states`, `atoms`, and `next`, which makes it ABI-relevant to tooling consuming RV traces.

## `sources/bpf-next/tools/virtio/Makefile`
Builds userspace virtio/vhost tests plus a helper module target. Important configuration is the large `CFLAGS` block that points into kernel headers, `try-run`/`cc-option` compiler feature probing, and `oot-build` for unsupported out-of-tree experiments. Risks are strong dependence on in-tree layout and the explicitly unsupported “OOT” path.

## `sources/bpf-next/tools/virtio/asm/barrier.h`
Architecture-specific memory barrier shim for userspace virtio tests on x86 and arm64. Important macros are `virt_mb()`, `virt_rmb()`, `virt_wmb()`, `virt_store_mb()`, and deliberate `abort()` definitions for generic `mb()`/`dma_*` to catch accidental misuse. Integration depends on `WRITE_ONCE()` for arm64; unsupported architectures fail at compile time.

## `sources/bpf-next/tools/virtio/crypto/hash.h`
Empty placeholder header. It exists for include-path compatibility only; there are no symbols or logic to study here.

## `sources/bpf-next/tools/virtio/generated/autoconf.h`
Empty generated-config stub. Its role is build compatibility for userspace test code that expects a kernel-style `autoconf.h`.

## `sources/bpf-next/tools/virtio/linux/bug.h`
Userspace `BUG()`/`BUG_ON()` shim backed by `abort()` and `assert()`. It depends on `asm/bug.h`; the main study note is that failures are process-terminating, not kernel-style diagnostics.

## `sources/bpf-next/tools/virtio/linux/build_bug.h`
Stubbed `BUILD_BUG_ON(x)` macro that expands to nothing. It preserves compile flow for tests but removes compile-time invariant checking.

## `sources/bpf-next/tools/virtio/linux/compiler.h`
Core compiler/annotation shim for the userspace virtio subtree. Important symbols are `READ_ONCE`, `WRITE_ONCE`, `data_race()`, `__aligned`, and `__must_check`, plus the `__user` redefine dance around kernel headers. Risk: this is only a partial semantic emulation of kernel compiler barriers and annotations.

## `sources/bpf-next/tools/virtio/linux/cpumask.h`
Minimal `struct cpumask` stub with a one-word bitmap. It is sufficient for compilation of helper code, not a full cpumask implementation.

## `sources/bpf-next/tools/virtio/linux/device.h`
Very small stubs for `struct device` and `struct device_driver`. The visible risk is a broken header guard pattern: it has `#ifndef LINUX_DEVICE_H` but never `#define`s it.

## `sources/bpf-next/tools/virtio/linux/dma-mapping.h`
Userspace DMA API emulation that maps “DMA” to host virtual/physical identities and `kmalloc()` memory. Important symbols are `dma_alloc_coherent`, `dma_map_single`, `dma_map_page`, and the no-op unmap/sync helpers; it explicitly rejects `CONFIG_HAS_DMA`. Study note: this is compile/test scaffolding, not real DMA behavior.

## `sources/bpf-next/tools/virtio/linux/err.h`
Kernel-style error-pointer helpers (`ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`). It integrates with code shared from the kernel and relies on `MAX_ERRNO` encoding conventions.

## `sources/bpf-next/tools/virtio/linux/export.h`
`EXPORT_SYMBOL*` stubs that reduce exports to `extern` declarations. Pure build glue; no runtime behavior.

## `sources/bpf-next/tools/virtio/linux/gfp.h`
Tiny GFP wrapper that only includes topology-related types. It is present to satisfy include dependencies, not to define allocator behavior.

## `sources/bpf-next/tools/virtio/linux/hrtimer.h`
Empty placeholder header for code that expects `linux/hrtimer.h`. No symbols are defined.

## `sources/bpf-next/tools/virtio/linux/irqreturn.h`
Thin include wrapper to reuse the real kernel `irqreturn.h` from the source tree. Its role is header-path normalization for userspace builds.

## `sources/bpf-next/tools/virtio/linux/kernel.h`
Main userspace kernel shim for the virtio tools subtree. It provides page/address translation helpers, allocator wrappers (`kmalloc`, `kzalloc`, `krealloc_array`, etc.), logging macros, `likely/unlikely`, `min`, and test control globals like `__kmalloc_fake`; risks include intentionally fake semantics (`synchronize_rcu()` asserts) and a visible `kzalloc()` null-dereference hazard if `kmalloc()` fails.

## `sources/bpf-next/tools/virtio/linux/kmemleak.h`
No-op `kmemleak_ignore()` stub. It exists so shared kernel code compiles unchanged.

## `sources/bpf-next/tools/virtio/linux/kmsan.h`
No-op KMSAN DMA hook. It preserves the signature of `kmsan_handle_dma()` but performs no tracking.

## `sources/bpf-next/tools/virtio/linux/mm_types.h`
Minimal `struct folio` wrapper that embeds `struct page`. This is enough for type compatibility with shared code.

## `sources/bpf-next/tools/virtio/linux/module.h`
Module-metadata shim for userspace/shared builds. It defines `MODULE_LICENSE`, default-empty `MODULE_AUTHOR`/`MODULE_DESCRIPTION`, and forward-declares `struct module`.

## `sources/bpf-next/tools/virtio/linux/printk.h`
Maps `printk`/`vprintk` to `printf`/`vprintf` and pulls in kernel log-level strings. It preserves API shape for shared code.

## `sources/bpf-next/tools/virtio/linux/ratelimit.h`
Minimal rate-limit stubs: `DEFINE_RATELIMIT_STATE` becomes an `int`, and `__ratelimit(x)` just dereferences it. Useful for compilation, not behavior fidelity.

## `sources/bpf-next/tools/virtio/linux/scatterlist.h`
A relatively complete userspace scatterlist helper layer. Important symbols are `struct scatterlist`, page-link bit encodings, `sg_set_page`, `sg_next`, `sg_init_table`, `sg_set_buf`, and `sg_phys`; the code depends on the fake `page`/address model from `kernel.h`. Risks are alignment assumptions and the fact that this mirrors kernel internals closely enough that subtle mismatches matter.

## `sources/bpf-next/tools/virtio/linux/slab.h`
Only defines GFP flag constants such as `GFP_KERNEL` and `__GFP_ZERO`. Like `device.h`, the header guard is malformed because `LINUX_SLAB_H` is never defined.

## `sources/bpf-next/tools/virtio/linux/spinlock.h`
Maps kernel spinlock APIs onto `pthread_spinlock_t`. Important integration points are the IRQ/BH wrapper variants, which all collapse to the same pthread lock semantics.

## `sources/bpf-next/tools/virtio/linux/thread_info.h`
Stubbed `check_copy_size()` that always succeeds. It suppresses hardening logic for userspace tests.

## `sources/bpf-next/tools/virtio/linux/topology.h`
Thin wrapper that only includes `linux/cpumask.h`. Pure type-plumbing.

## `sources/bpf-next/tools/virtio/linux/uaccess.h`
Userspace emulation of `put_user`, `get_user`, `copy_from_user`, and `copy_to_user`. It depends on `READ_ONCE`/`WRITE_ONCE` and a raw `volatile_memcpy()` implementation; the obvious limitation is the lack of real user/kernel address validation.

## `sources/bpf-next/tools/virtio/linux/ucopysize.h`
No-op object-size checking helpers for copy-to/from-user paths. It preserves interfaces like `check_copy_size()` but disables the actual hardening checks.

## `sources/bpf-next/tools/virtio/linux/uio.h`
Wrapper that includes the userspace `linux/uio.h` definitions after the local kernel shim. It exists so shared code can include a familiar path.

## `sources/bpf-next/tools/virtio/linux/virtio.h`
Thin include wrapper for the kernel’s `virtio.h`. Its job is path compatibility.

## `sources/bpf-next/tools/virtio/linux/virtio_byteorder.h`
Bridges asm byteorder, generic byteorder, and virtio-specific byteorder helpers into the userspace test tree. This is ABI-relevant for descriptor/ring layouts.

## `sources/bpf-next/tools/virtio/linux/virtio_config.h`
Path wrapper for the real kernel `virtio_config.h`. No local logic.

## `sources/bpf-next/tools/virtio/linux/virtio_ring.h`
Path wrapper for the real kernel `virtio_ring.h`. It is central to shared test/backend code.

## `sources/bpf-next/tools/virtio/linux/vringh.h`
Path wrapper for the kernel `vringh.h` with an added `limits.h` include. It supports the vringh userspace tests.

## `sources/bpf-next/tools/virtio/oot-stubs.h`
Fallback feature-bit macros for unsupported out-of-tree vhost module builds. It patches missing `VIRTIO_FEATURES_BITS` and `VIRTIO_U64` definitions.

## `sources/bpf-next/tools/virtio/ringtest/Makefile`
Builds multiple ring benchmark variants (`ring`, `virtio_ring_0_9`, `virtio_ring_poll`, `virtio_ring_inorder`, `ptr_ring`, `noring`). Its role is comparison infrastructure rather than kernel integration.

## `sources/bpf-next/tools/virtio/ringtest/main.c`
Benchmark harness that runs “guest” and “host” threads against a pluggable ring backend. Important globals/configuration are `runcycles`, `max_outstanding`, `batch`, `param`, `do_sleep`, `do_relax`, `do_exit`, and `ring_size`; key routines are `run_guest()`, `run_host()`, affinity setup, and eventfd-based signaling. Risks are assert-heavy failure handling and a seemingly redundant `--exit` flag because visible code never clears `do_exit`.

## `sources/bpf-next/tools/virtio/ringtest/main.h`
Shared benchmark ABI between the harness and ring backends. It defines the backend function contract, architecture-specific cycle waits, `vmexit()/vmentry()` overhead injection, memory barriers, `READ_ONCE`/`WRITE_ONCE`, and busy-wait behavior. Study note: the barrier code is part of what these benchmarks are trying to exercise, so it is not just utility code.

## `sources/bpf-next/tools/virtio/ringtest/noring.c`
Baseline backend with no real ring implementation. It forces immediate success/availability so the benchmark can measure framework overhead; most interrupt-related hooks deliberately `assert(0)` because they should not be used in this mode.

## `sources/bpf-next/tools/virtio/ringtest/ptr_ring.c`
Benchmark backend using the kernel `ptr_ring` implementation with local allocator/spinlock shims. Important symbols are the global `array`, `headcnt`/`tailcnt`, `alloc_ring()`, `add_inbuf()`, and the fake completion model in `get_buf()`. Risk: completion semantics are intentionally synthetic, so this measures `ptr_ring` mechanics, not a full producer/consumer protocol.

## `sources/bpf-next/tools/virtio/ringtest/ring.c`
Custom simple descriptor ring used as a benchmark target. Important pieces are `need_event()`, `struct desc`, guest/host state blocks, barriers A–D, and the event-index signaling logic in `kick_available()`/`call_used()`. The integration role is to compare a hand-rolled lockless ring against virtio-style rings; risks are the usual lockless ordering subtleties and the external assumption that `ring_size` is a power of two.

## `sources/bpf-next/tools/virtio/ringtest/run-on-all.sh`
Convenience script that reruns a benchmark across CPU affinity combinations. It chooses the last online CPU as host affinity and iterates guest affinities, skipping host==guest unless `--sleep` is used; study note: argument parsing is simple shell text matching and can be brittle.

## `sources/bpf-next/tools/virtio/ringtest/virtio_ring_0_9.c`
Partial virtio 0.9 ring implementation for benchmarking, kept close to kernel vring behavior. Important configuration comes from compile-time `RING_POLL` and `INORDER`, plus guest/host state, free-list handling, and event-index signaling via `vring_need_event()`. Risks are explicit experimental modes, 16-bit index wrap behavior, and the complexity of barrier placement.

## `sources/bpf-next/tools/virtio/ringtest/virtio_ring_inorder.c`
Specialization file that enables `INORDER` and reuses `virtio_ring_0_9.c`. Its role is variant selection with zero duplicated logic.

## `sources/bpf-next/tools/virtio/ringtest/virtio_ring_poll.c`
Specialization file that enables `RING_POLL` and reuses `virtio_ring_0_9.c`. Same integration pattern as the inorder variant.

## `sources/bpf-next/tools/virtio/uapi/linux/uio.h`
Simple wrapper to the system `sys/uio.h`. This lets code include a UAPI-style path.

## `sources/bpf-next/tools/virtio/uapi/linux/virtio_config.h`
Wrapper to the kernel UAPI `virtio_config.h`. Pure ABI/header exposure.

## `sources/bpf-next/tools/virtio/uapi/linux/virtio_ring.h`
Wrapper with include guard around the kernel UAPI `virtio_ring.h`. Relevant because ring layout is the stable ABI under test.

## `sources/bpf-next/tools/virtio/uapi/linux/virtio_types.h`
Wrapper to kernel UAPI virtio integer-type definitions. Used by userspace test programs that include kernel-style headers.

## `sources/bpf-next/tools/virtio/vhost_net_test.c`
End-to-end userspace test for `/dev/vhost-net` with TAP and AF_PACKET traffic. Important symbols are `struct vq_info`, `struct vdev_info`, `tun_alloc()`, `vhost_vq_setup()`, `vq_reset()`, `run_rx_test()`, and `run_tx_test()`, which exercise vring setup, backend attachment, and packet round-trips. Risks are strong environmental dependencies (devices, privileges, host networking) and assert-based error handling.

## `sources/bpf-next/tools/virtio/vhost_test/Makefile`
Small module Makefile building `vhost_test.o` and adding `-Idrivers/vhost`. It exists to compile the test backend against the in-tree driver code.

## `sources/bpf-next/tools/virtio/vhost_test/vhost_test.c`
Single-line wrapper that includes `test.c`. Integration role: expose the shared vhost test implementation as a module translation unit without duplicating source.

## `sources/bpf-next/tools/virtio/virtio-trace/Makefile`
Builds the `trace-agent` userspace helper from three object files. Very small build glue with pthread linkage.

## `sources/bpf-next/tools/virtio/virtio-trace/trace-agent-ctl.c`
Controller thread for the virtio-trace guest agent. Important logic is signal handling, `rw_ctl_init()`, `wait_order()`, and `rw_ctl_loop()`, which toggles global read/write activity based on host control messages and wakes worker threads via `cond_wakeup`. Risks are process-exit-on-error behavior and unsophisticated global-state synchronization.

## `sources/bpf-next/tools/virtio/virtio-trace/trace-agent-rw.c`
Per-CPU read/write worker implementation using `splice()` through a pipe buffer. Important pieces are `rw_thread_info_new()`, `rw_thread_init()`, `bind_cpu()`, and `rw_thread_main()`, which reads per-CPU `trace_pipe_raw` and forwards data to virtio-serial or stdout. Study note: it is throughput-oriented and intentionally avoids copying through userspace buffers where possible.

## `sources/bpf-next/tools/virtio/virtio-trace/trace-agent.c`
Main program for the virtio-trace guest agent. It discovers CPU count, constructs tracefs/debugfs input paths and virtio-port output paths, parses `-o`/`-s`, starts per-CPU RW threads, and runs the control loop. Risks include hard-coded filesystem paths and leaked path buffers returned by `make_path()`.

## `sources/bpf-next/tools/virtio/virtio-trace/trace-agent.h`
Shared interface for the trace agent. Important symbols are `struct agent_info`, `struct rw_thread_info`, globals controlling shutdown/notification, function prototypes for controller and worker code, and simple `pr_*` macros.

## `sources/bpf-next/tools/virtio/virtio_test.c`
Userspace test driver for `/dev/vhost-test`. Important parts are `vdev_info_init()`, `vq_info_add()`, `vhost_vq_setup()`, and `run_test()`, which exercise batching, delayed interrupts, optional ring resets, and basic virtqueue/vhost control flow. Risks are dependency on a custom test device and dense reset logic that relies on assert-driven invariants.

## `sources/bpf-next/tools/virtio/vringh_test.c`
Large userspace test suite for `vringh` and virtqueue interactions, including a parallel forked mode. Important pieces are the address-range callbacks (`getrange_iov`, `getrange_slow`), `parallel_test()`, custom fast `vringh_get_head()`, and many descriptor-shape tests, including indirect descriptors. Study note: this is one of the best files here for understanding vringh semantics because it exercises many edge cases explicitly.

## `sources/bpf-next/tools/virtio/xen/xen.h`
Tiny stub making `xen_domain()` always return 0. Its role is compile compatibility for code that conditionally references Xen.

## `sources/bpf-next/tools/wmi/Makefile`
Builds the sample WMI userspace tool against exported kernel UAPI headers. Straightforward install/clean rules; integration is with system userland, not in-kernel build machinery.

## `sources/bpf-next/tools/wmi/dell-smbios-example.c`
Example utility that talks to Dell SMBIOS over the WMI character device and token sysfs files. Important symbols are `run_wmi_smbios_cmd()`, `find_token()`, `query_token()`, `activate_token()`, and `query_buffer_size()`, which demonstrate both direct SMBIOS commands and token lookup/activation. Risks are hard-coded device paths, light error handling, and the assumption that the kernel/user ABI matches the included `linux/wmi.h`.

## `sources/bpf-next/tools/workqueue/wq_dump.py`
`drgn` script that dumps workqueue topology, pools, mappings, rescuers, and NUMA node activity. Important helpers are `cpumask_str()`, `wq_type_str()`, and the several reporting loops over `worker_pool_idr`, `workqueues`, and affinity scope globals from `prog`. Risk: the final NUMA-disabled branch calls `printf()` instead of `print()`, which would fail in Python.

## `sources/bpf-next/tools/workqueue/wq_monitor.py`
Periodic `drgn` monitor for aggregate workqueue stats. `WqStats` sums per-`pool_workqueue` counters and can print either a table or a Python dict; filters are regex-based and `SIGINT` stops the loop. Risks are that “json” mode does not actually emit JSON, and output depends on kernel stats field availability.

## `sources/bpf-next/tools/writeback/wb_monitor.py`
`drgn` monitor for writeback stats per backing device, optionally broken down by cgroup writeback instances. Important symbols are `WbStats`, `BdiStats`, page-to-kB conversion via `K()`, and the `-c` mode that prints per-`bdi_writeback` entries before aggregated BDI totals. Similar to `wq_monitor.py`, “json” mode prints Python dicts, not JSON text.

## `sources/bpf-next/usr/Kconfig`
Kconfig for initramfs selection and compression. Important options are `INITRAMFS_SOURCE`, `INITRAMFS_FORCE`, root UID/GID remapping, decompressor support (`RD_*`), and the built-in compression choice; its integration role is purely build configuration for the early userspace image.

## `sources/bpf-next/usr/Makefile`
Kbuild logic for producing `initramfs_data.o` from either an existing cpio blob or generated content. Important paths are the `compress-y` selection, direct-pass-through handling for `.cpio`/`.cpio.*`, dependency generation through `.initramfs_data.cpio.d`, and invocation of `gen_initramfs.sh`. Study note: this file is the integration hub between Kconfig, the host tools, and the final linker input.

## `sources/bpf-next/usr/dummy-include/endian.h`
Empty dummy libc header used by UAPI header self-tests. Its role is to satisfy include resolution only.

## `sources/bpf-next/usr/dummy-include/limits.h`
Minimal fallback `limits.h` for header tests. It only defines `INT_MAX` and `INT_MIN`, enough for exported headers that need those constants.

## `sources/bpf-next/usr/dummy-include/netinet/if_ether.h`
Empty dummy header for UAPI header compilation tests. No local symbols.

## `sources/bpf-next/usr/dummy-include/netinet/in.h`
Empty dummy header for exported-header tests. It exists to avoid pulling a real libc header.

## `sources/bpf-next/usr/dummy-include/stddef.h`
Tiny replacement `stddef.h` defining `offsetof` and `NULL`. It is used when exported headers are compiled in the restricted self-test environment.

## `sources/bpf-next/usr/dummy-include/stdint.h`
Dummy `stdint.h` that maps Linux fixed-width types to standard integer typedefs. Important for UAPI headers that expect libc integer names.

## `sources/bpf-next/usr/dummy-include/string.h`
Minimal builtin-backed `string.h` replacement defining `memset`, `memcpy`, and `strlen`. Used only in the header test environment.

## `sources/bpf-next/usr/dummy-include/sys/ioctl.h`
Empty dummy header. It exists for exported-header compilation compatibility.

## `sources/bpf-next/usr/dummy-include/sys/socket.h`
Minimal `sys/socket.h` replacement defining `struct sockaddr` and including `linux/socket.h`. It bridges Linux UAPI headers that assume libc socket types.

## `sources/bpf-next/usr/dummy-include/sys/time.h`
Thin wrapper to `linux/time.h`. Used for exported-header self-tests.

## `sources/bpf-next/usr/dummy-include/sys/types.h`
Empty dummy header for self-test builds. No local symbols.

## `sources/bpf-next/usr/dummy-include/time.h`
Empty dummy header for self-tests. It exists only to satisfy include paths.

## `sources/bpf-next/usr/dummy-include/unistd.h`
Empty dummy header for self-tests. No visible API is provided here.

## `sources/bpf-next/usr/gen_init_cpio.c`
Host tool that emits “newc” format cpio archives from a declarative file list. Important logic spans the per-entry creators (`cpio_mkfile`, `cpio_mknod`, `cpio_mkslink`, `cpio_mkgeneric`), checksum support, name/data padding, hard-link handling, environment-variable expansion in source paths, and the `file_handler_table` dispatch. Risks are fixed-size parsing buffers, heavy manual text parsing, and many filesystem/mtime edge cases being handled explicitly in userspace.

## `sources/bpf-next/usr/gen_initramfs.sh`
Shell front-end that converts source directories or list files into `gen_init_cpio` input, while also producing dependency files for Kbuild. Important functions are `filetype`, `parse`, `dir_filelist`, `input_file`, and the option handling for UID/GID remap and fixed timestamps. Risks are typical shell/path issues: `find`/`ls`/`readlink` parsing is not robust to unusual filenames.

## `sources/bpf-next/usr/include/Makefile`
Build rules for exported UAPI header self-tests. Important configuration includes the large `no-header-test*` and `uses-libc` blacklists, `hdrtest-flags`, the double-include guard check, optional C++ compilation, and invocation of `headers_check.pl`. Integration role: enforce that exported headers are standalone and userspace-safe.

## `sources/bpf-next/usr/include/headers_check.pl`
Perl validator for exported headers. It checks that `#include <asm*/linux*>` targets are actually exported, flags `extern`-style declarations that leak kernel internals to userspace, and discourages `#include <asm/types.h>` outside a few exceptions. Study note: the checks are heuristic and intentionally simple.

## `sources/bpf-next/usr/initramfs_data.S`
Assembler wrapper that embeds the generated/compressed initramfs blob with `.incbin`. Important exported symbol is `__initramfs_size`, emitted as `.quad` or `.long` depending on `CONFIG_64BIT`; this is ABI/linker-visible data for early boot.

## `sources/bpf-next/virt/Makefile`
Tiny Makefile that only descends into `lib/`. It is a build-structure file, not a logic file.

## `sources/bpf-next/virt/kvm/Kconfig`
Common KVM capability/configuration symbols shared across architectures. Important items are the capability flags around async PF, dirty ring modes, IRQ routing/bypass, guest memfd, PM notifier, MMIO, and compat support; the main study point is how arch code selects these feature gates.

## `sources/bpf-next/virt/kvm/async_pf.c`
Implements KVM asynchronous page fault handling using a per-vCPU queue plus workqueue execution. Important symbols are `kvm_async_pf_init/deinit`, `kvm_async_pf_vcpu_init`, `async_pf_execute()`, `kvm_setup_async_pf()`, `kvm_check_async_pf_completion()`, and `kvm_clear_async_pf_completion_queue()`, all of which coordinate arch hooks, mm pinning, and completion/wakeup. Risks are mostly lifetime/ordering related: work items can complete while teardown races, and the sync-vs-async build path changes behavior.

## `sources/bpf-next/virt/kvm/async_pf.h`
Public declarations for async PF support, with no-op stubs when `CONFIG_KVM_ASYNC_PF` is disabled. It is a small feature gate header.

## `sources/bpf-next/virt/kvm/binary_stats.c`
Shared implementation of the binary stats read ABI for VM/vCPU stats file descriptors. `kvm_stats_read()` lays out reads over header, fixed-size ID string, descriptors, and raw stats data according to offsets in `struct kvm_stats_header`. Study note: the file explicitly documents the ABI contract userspace is expected to follow.

## `sources/bpf-next/virt/kvm/coalesced_mmio.c`
Implements coalesced MMIO/PIO batching through a shared ring visible to userspace. Important pieces are `coalesced_mmio_in_range()`, `coalesced_mmio_write()`, `kvm_coalesced_mmio_init/free()`, and the VM ioctls that register/unregister batching zones on KVM I/O buses. Risks are ring-space exhaustion, user-controlled ring indices needing validation, and the intentionally relaxed userspace-facing unregister semantics.

## `sources/bpf-next/virt/kvm/coalesced_mmio.h`
Declarations for coalesced MMIO support plus stubbed inline no-ops when `CONFIG_KVM_MMIO` is off. Integration role is feature gating.

## `sources/bpf-next/virt/kvm/dirty_ring.c`
Core implementation of KVM dirty-ring tracking. Important logic includes ring allocation/free, used/full/soft-full checks, `kvm_dirty_ring_push()`, `kvm_dirty_ring_reset()` batching GFNs by slot/mask for MMU updates, and `kvm_dirty_ring_check_request()` forcing `KVM_EXIT_DIRTY_RING_FULL`. Risks are subtle ordering/concurrency rules and the implicit power-of-two indexing pattern via `& (ring->size - 1)`.

## `sources/bpf-next/virt/kvm/eventfd.c`
Large implementation of both `irqfd` and `ioeventfd` support for KVM. On the IRQ side, important flows are `irqfd_wakeup()`, `irqfd_inject()`, resampler management, assignment/deassignment, routing updates, and VM teardown; on the I/O side, `_ioeventfd`, `ioeventfd_write()`, and `kvm_assign/deassign_ioeventfd*()` translate MMIO/PIO writes into eventfd signals. Study note: this file is heavily about lifetime and locking discipline across eventfd waitqueues, SRCU, KVM routing, and workqueues.

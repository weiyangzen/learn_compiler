## `sources/bpf-next/samples/vfio-mdev/mdpy.c`
- Purpose: sample VFIO mediated PCI display device. It exposes a fake PCI config space plus a framebuffer-backed BAR and a separate VFIO graphics plane region for userspace consumers.
- Important symbols: `mdpy_types[]` defines three display profiles (`vga`, `xga`, `hd`) with DRM pixel format/geometry; `struct mdev_state` stores VFIO device state, config image, framebuffer, and type metadata; `mdpy_create_config_space()` synthesizes PCI identity/BAR/capability data; `mdpy_ioctl()` implements `VFIO_DEVICE_GET_INFO`, IRQ info, graphics plane query, and reset.
- Dependencies/integration: tightly coupled to Linux `mdev`, `vfio`, `vfio_iommufd_emulated_*`, PCI config constants, and DRM fourcc definitions. Module init registers an `mdev_driver`, a synthetic parent `device`, and mdev types under sysfs; `.mmap` maps `vmalloc_user()` framebuffer pages to userspace.
- Risks/study notes: `mdev_access()` writes framebuffer memory with `memcpy(mdev_state->memblk, buf, count)` after offset adjustment but without adding `pos`, so nonzero-offset writes appear wrong; reads do the same. `handle_pci_cfg_write()` only handles BAR0 probing/addressing. IRQs are reported as absent. Study VFIO region layout here: config space at offset 0, BAR/display memory at `PAGE_SIZE`, extra graphics plane index `16`.

## `sources/bpf-next/samples/vfio-mdev/mtty.c`
- Purpose: richer sample VFIO mediated PCI serial device emulating one or two 16550-like UART ports over PCI I/O BARs, plus VFIO migration and IRQ plumbing.
- Important symbols: `struct serial_port` models UART registers/FIFO state; `struct mdev_state` adds IRQ eventfds, migration state/files, per-region metadata, and two serial ports; `handle_bar_write()/handle_bar_read()` implement UART behavior; `mtty_set_state()` and helpers implement VFIO migration state machine with save/resume anon-inode files.
- Dependencies/integration: built on `vfio`, `mdev`, `eventfd`, `anon_inode`, PCI/UART register definitions, and VFIO migration/logging APIs. `mtty_driver` advertises availability through `get_available`, while `mtty_dev_ops` wires read/write/ioctl/close and emulated iommufd attach/bind hooks.
- Risks/study notes: sample code is stateful and lock-heavy; serial FIFO/interrupt behavior is approximate, not hardware-complete. `mdev_access()` decodes region index from the high bits of VFIO offset via `MTTY_VFIO_PCI_OFFSET_SHIFT`, unlike `mdpy`. Migration support only serializes `struct serial_port` array plus header; dirty logging ops are stubs returning success. Reset is deferred through `deferred_reset` and state mutex interplay, worth tracing carefully.

## `sources/bpf-next/samples/vfs/Makefile`
- Purpose: builds VFS userspace sample programs `test-fsmount`, `test-statx`, `mountinfo`, and `test-list-all-mounts`.
- Important configuration: `userprogs-always-y` means these are always built for the samples target; `userccflags` injects selftests and `usr/include` headers.
- Dependencies/integration: depends on the kernel samples userspace build rules and shared headers under `tools/testing/selftests/` and generated UAPI headers in `usr/include`.
- Risks/study notes: build success assumes recent exported mount/statx UAPI definitions; the extra include path to selftests is required by `test-list-all-mounts.c` for `pidfd.h`.

## `sources/bpf-next/samples/vfs/mountinfo.c`
- Purpose: userspace tool that reconstructs `/proc/self/mountinfo`-style output using new mount APIs: `pidfd_open`, `PIDFD_GET_MNT_NAMESPACE`, `listmount()`, and `statmount()`.
- Important symbols: local syscall wrappers `statmount()` and `listmount()`, formatting helpers `show_mnt_attrs()`, `show_propagation()`, `show_sb_flags()`, and traversal functions `dump_mountinfo()` / `dump_mounts()`.
- Dependencies/integration: relies on `samples-vfs.h` for UAPI structs/constants and raw syscall numbers. Optional `-r` iterates namespace tree via `NS_MNT_GET_NEXT`; `-e` prepends namespace/mount IDs in extended format.
- Risks/study notes: uses fixed `STATMOUNT_BUFSIZE` and `MAXMOUNTS`; oversized mount metadata or very large namespace lists require repeated `listmount()` pagination but not dynamic `statmount()` growth. `__NR_pidfd_open` fallback is `-1`, so older libc/kernel combos fail at runtime rather than compile time.

## `sources/bpf-next/samples/vfs/samples-vfs.h`
- Purpose: compatibility header for VFS samples, defining `statmount`, `mnt_id_req`, mount-namespace ioctls, syscall numbers, and flag bits when libc/UAPI headers lag.
- Important symbols: `struct statmount` mirrors kernel ABI including trailing string table offsets; `struct mnt_ns_info` carries namespace ID/count; many `STATMOUNT_*`, `MOUNT_ATTR_*`, and `MS_*` guards backfill missing constants.
- Dependencies/integration: shared by `mountinfo.c` and `test-list-all-mounts.c`; pulls in `linux/types.h`, `sys/ioctl.h`, and `sys/syscall.h`.
- Risks/study notes: this header is ABI-sensitive by design. Any kernel-side struct layout drift will break these samples unless the definitions stay synchronized. The `die_errno()` macro assumes `fprintf`/`exit` are visible from includers.

## `sources/bpf-next/samples/vfs/test-fsmount.c`
- Purpose: minimal demo of the fd-based mount API sequence `fsopen` -> `fsconfig` -> `fsmount` -> `move_mount`.
- Important symbols: inline syscall wrappers for `fsopen`, `fsmount`, `fsconfig`, `move_mount`; `E_fsconfig` wraps configuration errors by draining mount messages via `check_messages()`/`mount_error()`.
- Dependencies/integration: depends on raw mount syscalls from `<linux/mount.h>`/`<linux/unistd.h>`. Hardcodes an AFS source string and attaches the created mount at `/mnt`.
- Risks/study notes: this is environment-dependent and privileged. It assumes AFS support and a writable `/mnt`; no cleanup/unmount logic is provided. Good sample for the fscontext error-message stream semantics.

## `sources/bpf-next/samples/vfs/test-list-all-mounts.c`
- Purpose: enumerates every mount in the current and descendant mount namespaces, printing selected `statmount()` fields plus optional uid/gid idmaps.
- Important symbols: `sys_statmount()` dynamically resizes the result buffer on `EOVERFLOW`; `sys_listmount()` iterates batches of mount IDs; main loop uses `NS_MNT_GET_NEXT` to move between namespaces.
- Dependencies/integration: uses `samples-vfs.h` plus selftests `pidfd.h` wrapper for `sys_pidfd_open()`. Requests a larger `STATMOUNT_*` mask than `mountinfo.c`, including UID/GID maps.
- Risks/study notes: output is intentionally diagnostic, not `/proc`-compatible. The goto-based namespace rollover is simple but easy to misread. Dynamic buffer growth here is the safer pattern compared with fixed-size `mountinfo.c`.

## `sources/bpf-next/samples/vfs/test-statx.c`
- Purpose: exerciser for the `statx()` syscall that prints human-readable metadata or raw hex dump of the returned struct.
- Important symbols: private `statx()` syscall wrapper, `print_time()`, `dump_statx()`, and `dump_hex()`. CLI switches adjust sync behavior, symlink following, basic stats mask, automount suppression, and raw dumping.
- Dependencies/integration: uses Linux `stat.h`/`fcntl.h` UAPI and works around libc symbol/header conflicts by temporarily redefining `statx` names during include.
- Risks/study notes: prints only requested/returned fields based on `stx_mask`, so output varies by filesystem/kernel. The attribute visualization string is hardcoded to current known flag positions; extending kernel bits would require updating that representation.

## `sources/bpf-next/samples/watch_queue/Makefile`
- Purpose: builds the `watch_test` userspace sample.
- Important configuration: `userprogs-always-y += watch_test`; `userccflags += -I usr/include` ensures exported UAPI headers are found.
- Dependencies/integration: uses the kernel samples userspace infrastructure and installed `linux/watch_queue.h` / `linux/keyctl.h`.
- Risks/study notes: nothing complex here; buildability mainly tracks whether the tree exports watch queue UAPI.

## `sources/bpf-next/samples/watch_queue/watch_test.c`
- Purpose: demonstrates the watch queue notification pipe API by subscribing to keyring change notifications and decoding records read from the pipe.
- Important symbols: `keyctl_watch_key()` syscall wrapper; `consumer()` parses variable-length `watch_notification` records and dispatches to `saw_key_change()`; static `filter` subscribes to all key notification subtypes.
- Dependencies/integration: depends on `pipe2(..., O_NOTIFICATION_PIPE)`, watch queue ioctls, and `KEYCTL_WATCH_KEY`. Registers watches on both session and user keyrings.
- Risks/study notes: read buffer is fixed at 433 bytes and parser copies at most 128 bytes per notification header decode, matching expected record-size constraints. Runtime requires kernel watch_queue support and key retention features; otherwise setup ioctls/syscalls fail immediately.

## `sources/bpf-next/samples/watchdog/Makefile`
- Purpose: builds the `watchdog-simple` userspace sample.
- Important configuration: single `userprogs-always-y += watchdog-simple` target.
- Dependencies/integration: uses standard samples userspace build rules only.
- Risks/study notes: no special include flags; extremely simple sample.

## `sources/bpf-next/samples/watchdog/watchdog-simple.c`
- Purpose: tiny watchdog keepalive loop that opens `/dev/watchdog` and writes a byte every 10 seconds.
- Important symbols: only `main()`, using `open`, `write`, `sleep`, and `close`.
- Dependencies/integration: assumes a kernel watchdog device implementing the classic character-device API.
- Risks/study notes: no timeout negotiation, no magic-close handling, and it loops forever until write failure. On real systems, opening `/dev/watchdog` may arm a hardware reset path, so this is operationally significant despite trivial code.

## `sources/bpf-next/samples/workqueue/stall_detector/Makefile`
- Purpose: declares the out-of-tree sample module build for `wq_stall.o`.
- Important configuration: `obj-m += wq_stall.o` makes it a loadable module under `make M=samples/workqueue/stall_detector modules`.
- Dependencies/integration: uses normal kbuild module flow.
- Risks/study notes: module intentionally triggers watchdog diagnostics; not a benign sample.

## `sources/bpf-next/samples/workqueue/stall_detector/wq_stall.c`
- Purpose: deliberate repro module for workqueue stall detection by making a worker sleep after clearing `PF_WQ_WORKER`, leaving queued work stranded.
- Important symbols: `stall_work1_fn()` queues `stall_work2`, clears `current->flags &~= PF_WQ_WORKER`, then blocks in `wait_event_idle()`; `stall_work2_fn()` logs when/if it eventually runs; module exit wakes the waiter and flushes both works.
- Dependencies/integration: built on core workqueue APIs, wait queues, atomics, and scheduler flags. The comments explain the exact interaction with `pool->nr_running`, `need_more_worker()`, and watchdog firing.
- Risks/study notes: this intentionally corrupts normal workqueue invariants and should only be used for detector testing. The sample is especially useful for understanding why `PF_WQ_WORKER` bookkeeping matters to concurrency management.

## `sources/bpf-next/scripts/Makefile`
- Purpose: top-level kbuild script for host-side helper programs under `scripts/`.
- Important configuration: `hostprogs-always-*` ties tool builds to kernel config options; `sorttable-objs` and `tracepoint-update-objs` declare multi-object host tools; Rust target generation emits `target.json` when `CONFIG_RUST` and supported arch are enabled.
- Dependencies/integration: threads tool-specific `HOSTCFLAGS`/`HOSTLDLIBS`, conditionally descends into subdirs like `gcc-plugins`, `genksyms`, `mod`, and preprocesses `module.lds` on demand.
- Risks/study notes: this file is central to build-tool bootstrapping. The generated Rust target path depends on `scripts/generate_rust_target` and `include/config/auto.conf`; `HOSTPKG_CONFIG` probes for libcrypto for `sign-file`.

## `sources/bpf-next/scripts/as-version.sh`
- Purpose: probes assembler identity/version and enforces a minimum binutils version unless Clang integrated assembler is explicitly selected.
- Important symbols: `get_canonical_version()` normalizes `x.y.z` into comparable integers; `check_integrated_as()` special-cases `-fintegrated-as`; final logic shells out to `min-tool-version.sh`.
- Dependencies/integration: invoked from build logic to validate toolchain readiness. It runs the compiler driver with `-Wa,--version` against an empty assembler input.
- Risks/study notes: only recognizes GNU assembler output; unknown assemblers hard-fail. Snapshot versions with extra fields are truncated after three components, and distro release suffixes after `-` are stripped.

## `sources/bpf-next/scripts/asn1_compiler.c`
- Purpose: host utility that tokenizes a simplified ASN.1 grammar, parses type definitions, and emits a C bytecode/state-machine decoder plus header declarations.
- Important symbols: token/directive tables (`enum token_type`, `directives[]`, `token_to_tag[]`), parse structures (`struct token`, `struct type`, `struct element`, `struct action`), front-end stages `tokenise()`, `build_type_list()`, `parse()`, and back-end `render()`.
- Dependencies/integration: consumes grammar input file and produces `<grammar>.asn1.c` / `.h` using Linux ASN.1 BER bytecode opcodes from `linux/asn1_ber_bytecode.h`. Generated output exposes `const struct asn1_decoder <grammar>_decoder`.
- Risks/study notes: parser intentionally supports only a subset of ASN.1; `SET` is explicitly unsupported at render time and exits. It uses token-array allocation proportional to half the input size and many `exit(1)` parse failures, so it is tooling, not a library. Good study path: tokenization -> type index via `bsearch` -> recursive `parse_type()` -> two-pass bytecode layout.

## `sources/bpf-next/scripts/atomic/atomic-tbl.sh`
- Purpose: shared shell library for generating atomic API headers and Rust helpers from the declarative `atomics.tbl`.
- Important symbols: metadata predicates (`meta_has_ret`, `meta_has_acquire`, etc.), template lookup (`find_template*`), type/name generation (`gen_ret_type`, `gen_param*`, `gen_args`), documentation text helpers, and prototype expansion (`gen_proto*`).
- Dependencies/integration: sourced by all `scripts/atomic/gen-*` scripts. It assumes `ATOMICDIR` is set by the caller and uses shell templating files under `fallbacks/` and `kerneldoc/`.
- Risks/study notes: generation semantics are encoded compactly in single-letter `meta` values; understanding those helpers is prerequisite to understanding all produced atomic variants. Several functions rely on shell globals (`meta`, `atomic`) in subtle ways.

## `sources/bpf-next/scripts/atomic/atomics.tbl`
- Purpose: declarative spec for atomic operation families to generate across `atomic_t`, `atomic64_t`, and `atomic_long_t`.
- Important configuration: columns are `name`, `meta`, `args...`; meta letters encode return type and memory-order variant generation (`B/b/v/I/R/F/l/s`); args encode pointer/base/const-pointer parameter kinds.
- Dependencies/integration: consumed by `gen-atomic-fallback.sh`, `gen-atomic-instrumented.sh`, `gen-atomic-long.sh`, and `gen-rust-atomic-helpers.sh`.
- Risks/study notes: small table, large blast radius. Adding or changing one row affects multiple generated headers and Rust helper glue. Study alongside `atomic-tbl.sh` to decode `fetch_`, `_return`, acquire/release/relaxed expansion.

## `sources/bpf-next/scripts/atomic/gen-atomic-fallback.sh`
- Purpose: generates `include/linux/atomic/atomic-arch-fallback.h`, providing raw atomic wrappers that dispatch to arch primitives or synthesized fallback implementations.
- Important symbols: `gen_proto_order_variant()` is the core decision tree for choosing `arch_*`, relaxed/full-order fallbacks, or template-generated bodies; helper generators also emit `xchg`, `cmpxchg`, and `try_cmpxchg` macro fallback families.
- Dependencies/integration: sources `atomic-tbl.sh`, reads `atomics.tbl`, and includes `asm-generic/atomic64.h` when `CONFIG_GENERIC_ATOMIC64`.
- Risks/study notes: output correctness depends on arch symbol naming conventions like `arch_atomic_add_return_relaxed`. Missing templates intentionally become preprocessor errors. This file generates raw/no-instrumentation interfaces, not the public instrumented API.

## `sources/bpf-next/scripts/atomic/gen-atomic-instrumented.sh`
- Purpose: generates `include/linux/atomic/atomic-instrumented.h`, the public atomic wrappers that add KASAN/KCSAN/instrumentation hooks around raw operations.
- Important symbols: `gen_param_check()` and `gen_params_checks()` select `instrument_atomic_read`, `instrument_atomic_write`, `instrument_atomic_read_write`, `instrument_read_write`, and memory-barrier hooks; `gen_xchg()` emits macro wrappers for exchange/cmpxchg families.
- Dependencies/integration: sources `atomic-tbl.sh`; generated header includes `linux/instrumented.h` and calls `raw_atomic*` functions/macros.
- Risks/study notes: comment typos aside, the distinction between instrumented and raw APIs is the key design point. Release/full-order variants inject `kcsan_release()` or `kcsan_mb()` before the raw operation, so generated semantics are partly in this script, not only in arch code.

## `sources/bpf-next/scripts/atomic/gen-atomic-long.sh`
- Purpose: generates `include/linux/atomic/atomic-long.h`, mapping `atomic_long_t` operations to `atomic_t` on 32-bit or `atomic64_t` on 64-bit.
- Important symbols: `raw_atomic_long_*` wrappers select implementation with `#ifdef CONFIG_64BIT`; `gen_args_cast()` handles pointer argument casting across 32/64-bit backends.
- Dependencies/integration: sources `atomic-tbl.sh`, consumes `atomics.tbl`, and depends on previously defined `raw_atomic_*` / `raw_atomic64_*` interfaces.
- Risks/study notes: this is mostly type-adaptation glue. Pointer-typed args in operations like `try_cmpxchg` need the cast helpers to preserve signature shape across backend widths.

## `sources/bpf-next/scripts/atomic/gen-atomics.sh`
- Purpose: orchestration script that regenerates multiple atomic headers and Rust helper C glue in one pass.
- Important symbols: the here-doc lists generator script -> output header mappings; after each generation it appends a `sha1sum` comment to the generated file.
- Dependencies/integration: expects sibling generator scripts and writes under `include/linux/...` and `rust/helpers/atomic.c` relative to the kernel tree.
- Risks/study notes: the trailing hash acts as a cheap content marker for generated artifacts. The script hardcodes `/bin/sh` for sub-generators and assumes output directories already exist.

## `sources/bpf-next/scripts/atomic/gen-rust-atomic-helpers.sh`
- Purpose: generates C helper wrappers exported to Rust for atomic and atomic64 operations.
- Important symbols: `gen_proto_order_variant()` emits `__rust_helper` functions named `rust_helper_<atomic op>` that forward directly to the C atomic API.
- Dependencies/integration: sources `atomic-tbl.sh`, consumes `atomics.tbl`, includes `linux/atomic.h`, and writes the generated C under `rust/helpers/atomic.c`.
- Risks/study notes: unlike the fallback generator, this script targets the public instrumented API names, not `raw_*`. It does not generate `atomic_long` helpers, only `atomic` and `atomic64`.

## `sources/bpf-next/scripts/basic/Makefile`
- Purpose: kbuild rules for core early host utilities in `scripts/basic`, primarily `fixdep` and generated support artifacts.
- Important configuration: `hostprogs-always-y += fixdep`; `randstruct.seed` is generated before plugin/Clang randstruct consumers; `integer-wrap.h` is touched when ignore list changes to force rebuilds.
- Dependencies/integration: hooks into generated files under `include/generated/` and uses `scripts/gen-randstruct-seed.sh`.
- Risks/study notes: this is bootstrap-critical: `fixdep` must exist very early in the build, and the generated stamp-like targets intentionally trigger wider rebuilds when sanitizer-related inputs change.

## `sources/bpf-next/scripts/basic/fixdep.c`
- Purpose: host tool that transforms compiler `.d` dependency files into kbuild `.cmd` fragments while replacing broad `autoconf.h` dependencies with fine-grained `include/config/*` symbol deps.
- Important symbols: hash tables for seen config/file items, `parse_config_file()` scanning `CONFIG_*` tokens, `parse_dep_file()` parsing make-style depfiles and emitting `savedcmd_*`, `source_*`, and `deps_*` variables.
- Dependencies/integration: integral to kbuild incremental rebuild logic; reads prereq files to grep config symbols, ignores `include/generated/autoconf.h`, and skips parsing binary Rust artifacts like `.rlib`/`.rmeta`.
- Risks/study notes: correctness relies on over-approximation, not full C parsing. It can add extra rebuild triggers from comments, which is acceptable by design. Study the output contract comments: `modpost` also parses the generated variable assignments.

## `sources/bpf-next/scripts/bootgraph.pl`
- Purpose: converts `dmesg` with `printk.time=1` and `initcall_debug` into an SVG timeline of initcalls and async waits.
- Important symbols: regex-driven extraction into `%start`, `%end`, `%type`, `%pids`; optional `-header` adds `uname -a` and `date`; SVG emission uses color rotation by PID row and a duration threshold to filter short events.
- Dependencies/integration: consumes kernel boot logs from stdin and emits standalone SVG to stdout.
- Risks/study notes: parsing is heuristic and tied to specific printk formats like `calling`, `initcall ... returned`, `async_waiting`, `async_continuing`. Function names are keyed as strings, so repeated names could collide if the log format reused them unusually.

## `sources/bpf-next/scripts/bpf_doc.py`
- Purpose: parses `include/uapi/linux/bpf.h` comments and enums/macros to generate helper/syscall documentation in RST/JSON or a helper-declaration header for BPF C programs.
- Important symbols: `HeaderParser` extracts syscall docs, helper docs, enum positions/IDs, and validates ordering/grouping; printer classes render helpers/syscalls as RST, JSON, or a C header; `Helper.proto_break_down()` normalizes prototypes for structured output.
- Dependencies/integration: uses regex-heavy parsing of BPF header comment conventions, `git`/`make kernelversion` for version metadata, and command-line switches `--header` / `--json`. Output targets are keyed by `printers`.
- Risks/study notes: parser is format-sensitive and will fail hard on comment layout drift. It deliberately checks that helper comment order matches `enum bpf_func_id` position and that every documented helper maps to `___BPF_FUNC_MAPPER`, making it both generator and consistency checker.

## `sources/bpf-next/scripts/cc-can-link.sh`
- Purpose: quick compiler-driver probe that tests whether `$@` can successfully link a trivial C program with fatal linker warnings enabled.
- Important symbols: the here-doc C snippet and invocation flags `-Werror -Wl,--fatal-warnings -x c - -o /dev/null`.
- Dependencies/integration: likely used from make logic as a boolean capability check.
- Risks/study notes: stdout/stderr are suppressed; success is purely exit status. This tests full compile+link, not just preprocessing or codegen.

## `sources/bpf-next/scripts/cc-version.sh`
- Purpose: identifies the active C compiler as GCC or Clang, computes canonical version, and enforces a minimum supported version.
- Important symbols: `get_c_compiler_info()` preprocesses a tiny source to inspect predefined macros; `get_canonical_version()` normalizes version tuples; final case statement chooses minimum version via `min-tool-version.sh`.
- Dependencies/integration: build-time toolchain gate used by kbuild. Supports multiword compiler commands because it preserves original `$@`.
- Risks/study notes: only GCC and Clang are recognized. Unknown compilers hard-fail even if otherwise compatible.

## `sources/bpf-next/scripts/check-function-names.sh`
- Purpose: rejects object files containing function symbols whose names would create section-name ambiguity under `-ffunction-sections`.
- Important symbols: `nm | awk | grep -E` pipeline filters text/weak text symbols matching reserved prefixes like `startup`, `exit`, `split`, `unlikely`, `hot`, `unknown`.
- Dependencies/integration: intended as a post-compile validation step against `.o` files.
- Risks/study notes: match is name-based only. It emits one error per bad symbol and exits nonzero. Useful to connect with linker script expectations mentioned in the header comment.

## `sources/bpf-next/scripts/check-uapi.sh`
- Purpose: ABI compatibility checker for installed UAPI headers across git refs or dirty-tree changes using `headers_install`, compile-to-shared-object, and `abidiff`.
- Important symbols: `gen_suppressions()` builds libabigail suppressions for common enum-tail and padding patterns; `install_headers()` materializes header trees for two refs; `compare_abi()` compiles each header and compares the resulting binary ABIs; exit codes distinguish success, ABI failure, and prerequisite failure.
- Dependencies/integration: depends on Git, `make headers_install`, `abidiff`, a working cross/compiler toolchain, and architecture selection. It skips headers listed as non-compilable by `usr/include/Makefile`.
- Risks/study notes: this is sophisticated but heuristic. It only checks headers that existed in the older ref, ignores pure additions, and can optionally ignore ambiguous layout growth. Runtime cost scales with header count and parallelism. Good study path: prerequisites -> header install trees -> per-header compile -> `abidiff` filtering.

## `sources/bpf-next/scripts/check_extable.sh`
- Purpose: validates that relocations from an object's `__ex_table` point only to expected executable sections, diagnosing suspicious references.
- Important symbols: white list `.text,.fixup`; helpers parse `objdump` output to map relocations back to sections/symbols; special handling for `.altinstr_replacement` traces through `.altinstructions` to the real target.
- Dependencies/integration: uses `file`, `objdump`, `addr2line`, Bash functions, and expects ELF objects.
- Risks/study notes: executable but non-whitelisted targets only warn; non-executable targets are hard errors. Debug info is optional but strongly improves diagnostics. The script relies heavily on current `objdump` text formats.

## `sources/bpf-next/scripts/checkdeclares.pl`
- Purpose: scans headers for duplicate forward declarations of the same `struct`.
- Important symbols: simple regex `^\s*struct\s*(\w*);$` and per-file hash counts.
- Dependencies/integration: standalone Perl linter over specified files.
- Risks/study notes: intentionally naive: it ignores macros/ifdef structure and only matches plain forward declarations, so it is best used for manual cleanup rather than strict CI enforcement without context.

## `sources/bpf-next/scripts/checker-valid.sh`
- Purpose: checks whether a static-analysis/compiler frontend command supports a small source using `__typeof_unqual__`, returning `1`/`0`-like stdout via `awk`.
- Important symbols: temp-file creation, tiny test source, and the final `$@ ... | awk '/error/{c=0}END{print c}'`.
- Dependencies/integration: intended as a capability probe for tools like `sparse`; note the comment that sparse may exit 0 even on errors, so stderr content is examined.
- Risks/study notes: output is a printed digit, not exit status, so callers must consume stdout. The script itself exits on shell errors due to `set -eu`.

## `sources/bpf-next/scripts/checkincludes.pl`
- Purpose: reports or removes duplicate `#include` directives in source files.
- Important symbols: `-r` enables in-place rewrite; otherwise it only warns. Duplicate detection is per exact include target string captured by regex.
- Dependencies/integration: standalone Perl maintenance tool over provided file paths.
- Risks/study notes: like `checkdeclares.pl`, it is macro/ifdef unaware and may produce false positives in conditional code. In remove mode it preserves only the last remaining instance as counts decrement, which is simple but not semantics-aware.

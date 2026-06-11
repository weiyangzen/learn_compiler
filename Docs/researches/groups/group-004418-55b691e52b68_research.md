## `sources/bpf-next/tools/gpio/Makefile`
- Builds four GPIO user tools: `lsgpio`, `gpio-hammer`, `gpio-event-mon`, and `gpio-watch`. It normalizes `srctree`, disables built-in make rules, adds `-D_GNU_SOURCE -I$(OUTPUT)include`, and reuses the kernel tools build system via `tools/build/Makefile.include`.
- `prepare` materializes `$(OUTPUT)include/linux/gpio.h` as a symlink to the UAPI header, which is the ABI anchor for the C sources. `gpio-utils` is built as a shared intermediate object for multiple binaries; `gpio-watch` is standalone.
- Integration note: this Makefile is designed to work both in-tree and from selftests/out-of-tree contexts. Risk: build correctness depends on generated/symlinked UAPI headers matching the running kernel ABI.

## `sources/bpf-next/tools/gpio/gpio-event-mon.c`
- Userspace GPIO edge monitor built on the v2 character-device API. `main()` parses line offsets and config flags, fills `struct gpio_v2_line_config`, then `monitor_device()` requests lines, reads initial values, and streams `struct gpio_v2_line_event`.
- Important symbols: `EDGE_FLAGS`, `gpiotools_request_line()`, `gpiotools_get_values()`, and per-line debounce via `config.attrs[attr]` with `GPIO_V2_LINE_ATTR_ID_DEBOUNCE`. It depends on `/dev/<gpiochip>`, `<linux/gpio.h>`, and helpers from `gpio-utils.h`.
- Risks/study notes: `errno == -EAGAIN` is likely wrong because `errno` is positive, so the nonblocking retry path looks broken. `config.num_attrs` is incremented without any visible bounds check against the kernel struct’s attr capacity.

## `sources/bpf-next/tools/gpio/gpio-hammer.c`
- Simple GPIO output exerciser: requests one or more lines as outputs, toggles all bits once per second, and prints current states with a spinner. It demonstrates repeated `GET/SET_VALUES` use on an already-requested line fd.
- Important symbols: `hammer_device()`, `gpiotools_request_line()`, `gpiotools_change_bit()`, `gpiotools_set_values()`, and `gpiotools_get_values()`. CLI uses repeated `-o` offsets, `-n` device, and optional `-c` loop count.
- Risks/study notes: it uses legacy `GPIOHANDLES_MAX`, while the rest of this directory uses v2 APIs and `GPIO_V2_LINES_MAX`; that mix is worth checking against current headers. The printed over-limit message likely overcounts by one because `i` is incremented after parsing.

## `sources/bpf-next/tools/gpio/gpio-sloppy-logic-analyzer.sh`
- Shell helper around the kernel “sloppy GPIO logic analyzer” debugfs interface. It isolates a CPU, configures sampling rate/buffer size/trigger, kicks capture in the background, then packages debugfs output into a Sigrok `.sr` zip.
- Important functions: `parse_si()`, `init_cpu()`, `parse_triggerdat()`, and `do_capture()`. Dependencies are explicit: debugfs under `/sys/kernel/debug/gpio-sloppy-logic-analyzer`, cpusets/cgroup mounts, `taskset`, `zip`, `ip`, `ps`, and writable sysfs/debugfs knobs.
- Risks/study notes: this script mutates system CPU affinity, IRQ affinity, workqueue masks, RCU stall behavior, and cpufreq governor, so it is operationally invasive. Trigger encoding is byte-oriented and capped at `max_chans=8`.

## `sources/bpf-next/tools/gpio/gpio-utils.c`
- Shared helper library for GPIO tools, wrapping the v2 chardev ioctls and offering both persistent-fd APIs (`request_line`, `get_values`, `set_values`) and one-shot convenience APIs (`get`, `gets`, `set`, `sets`).
- Important symbols: `gpiotools_request_line()`, `gpiotools_gets()`, `gpiotools_sets()`, and constant `CONSUMER`. Dependencies are `/dev/<gpiochip>`, `GPIO_V2_GET_LINE_IOCTL`, `GPIO_V2_LINE_{GET,SET}_VALUES_IOCTL`, and bit helpers from `gpio-utils.h`.
- Risks/study notes: comments say “return the errno” but implementations return negative errno-style values. `gpiotools_gets()` does not zero-initialize `lv.mask`/`lv.bits` before setting bits, which is a visible correctness risk.

## `sources/bpf-next/tools/gpio/gpio-utils.h`
- Public helper header for the GPIO tools. It declares the request/get/set/release APIs and provides inline bit operations over `__u64` masks used by `struct gpio_v2_line_values`.
- Important symbols: `check_prefix()`, `gpiotools_set_bit()`, `gpiotools_change_bit()`, `gpiotools_test_bit()`, and `gpiotools_assign_bit()`. It depends on `<linux/types.h>` and kernel bit macros such as `_BITULL`.
- Study note: this header is the narrow utility layer that keeps tool code mostly focused on argument parsing and output formatting. ABI sensitivity comes from matching the v2 GPIO UAPI layout.

## `sources/bpf-next/tools/gpio/gpio-watch.c`
- Watches unrequested GPIO lines for metadata changes using `GPIO_V2_GET_LINEINFO_WATCH_IOCTL`. It opens a gpiochip node, registers watches for given offsets, then polls and reads `struct gpio_v2_line_info_changed` events forever.
- Important symbols: `GPIO_V2_LINE_CHANGED_{REQUESTED,RELEASED,CONFIG}` and `struct pollfd`. Dependencies are the gpiochip device node and the v2 GPIO UAPI.
- Risks/study notes: this tool monitors line ownership/config state, not signal edges; that makes it complementary to `gpio-event-mon`. CLI is intentionally minimal and does not support named-chip discovery.

## `sources/bpf-next/tools/gpio/lsgpio.c`
- Lists GPIO chips and per-line metadata from the GPIO chardev API. `list_device()` opens `/dev/<gpiochip>`, retrieves `gpiochip_info`, then iterates `GPIO_V2_GET_LINEINFO_IOCTL` across all lines.
- Important symbols: `struct gpio_flag flagnames[]`, `print_attributes()`, `GPIO_GET_CHIPINFO_IOCTL`, and `GPIO_V2_LINE_ATTR_ID_DEBOUNCE`. It depends on `/dev`, directory scanning, and `gpio-utils.h` only for `ARRAY_SIZE` and `check_prefix()`.
- Risks/study notes: useful as the discovery front-end for the other GPIO tools. The `while (ent = readdir(dp), ent)` pattern is deliberate C idiom but easy to misread during study.

## `sources/bpf-next/tools/hv/Makefile`
- Builds Hyper-V integration daemons `hv_kvp_daemon`, `hv_vss_daemon`, and conditionally `hv_fcopy_uio_daemon` on x86/x86_64, plus installs helper scripts. It uses the shared kernel tools build flow and adds `-Wno-address-of-packed-member`.
- Important configuration: `sbindir`, `libexecdir`, `sharedstatedir`, and `ALL_SCRIPTS` (`hv_get_dhcp_info.sh`, `hv_get_dns_info.sh`, `hv_set_ifconfig.sh`). `install` also ships `lsvmbus`.
- Integration note: this directory mixes long-running daemons with distro-specific shell hooks. ABI dependence is on `linux/hyperv.h` and the user/kernel `/dev/vmbus/*` interfaces.

## `sources/bpf-next/tools/hv/hv_fcopy_uio_daemon.c`
- Implements host-to-guest Hyper-V file copy over a UIO-mapped VMBus channel. It discovers the fcopy device/channel in sysfs, maps the ring buffer, negotiates IC versions, then processes `START_FILE_COPY`, `WRITE_TO_FILE`, and `COMPLETE_FCOPY` messages.
- Important symbols: `get_ring_buffer_size()`, `hv_fcopy_create_file()`, `vmbus_prep_negotiate_resp()`, `hv_fcopy_send_data()`, `fcopy_pkt_process()`, and `vmbus_uio_map()/rte_vmbus_chan_recv_raw()/rte_vmbus_chan_send()`. Dependencies are `linux/hyperv.h`, `vmbus_bufring.h`, `/sys/bus/vmbus/devices/...`, and `/dev/uio*`.
- Risks/study notes: `wcstoutf8()` is lossy and only preserves ASCII, replacing non-ASCII UTF-16 code units with `'X'`. Path handling mutates `path_name` in place during directory creation and assumes host-provided strings fit `W_MAX_PATH`.

## `sources/bpf-next/tools/hv/hv_get_dhcp_info.sh`
- Distro-specific helper queried by `hv_kvp_daemon` to report whether an interface uses DHCP. It inspects `/etc/sysconfig/network-scripts/ifcfg-$1` and prints `Enabled` if any line contains `dhcp`, else `Disabled`.
- Integration role: external policy hook invoked via `popen()`, so daemon correctness depends on this script’s stdout contract rather than exit codes. It targets classic RHEL-style network config layout.
- Risks/study notes: grep-based detection is intentionally simple but coarse; it can match unrelated text and is not portable beyond that config format.

## `sources/bpf-next/tools/hv/hv_get_dns_info.sh`
- Minimal helper that prints nameserver values from `/etc/resolv.conf` using `awk`. `hv_kvp_daemon` consumes the output as semicolon-joined DNS entries.
- Dependencies are only `/etc/resolv.conf` and a POSIX shell/awk environment. This keeps the daemon itself distro-agnostic for DNS discovery.
- Risk: it reflects resolver state, not necessarily per-interface DNS or NetworkManager profile state.

## `sources/bpf-next/tools/hv/hv_kvp_daemon.c`
- Main Hyper-V KVP daemon. It registers with `/dev/vmbus/hv_kvp`, maintains on-disk KVP pools under `/var/lib/hyperv/.kvp_pool_*`, serves get/set/delete/enumerate requests, and handles IP-info exchange by translating Hyper-V structures to local network config.
- Important symbols: `struct kvp_record`, `struct kvp_file_state`, `kvp_file_init()`, `kvp_key_add_or_modify()`, `kvp_get_ip_info()`, `kvp_set_ip_info()`, `kvp_get_os_info()`, and the KVP op switch in `main()`. Dependencies span `linux/hyperv.h`, `/sys/class/net`, `/etc/os-release`, helper scripts in `KVP_SCRIPTS_PATH`, `getifaddrs()`, and `/dev/vmbus/hv_kvp`.
- Risks/study notes: this file is both protocol engine and distro integration layer, so it is the most stateful component here. Several paths shell out via `popen()/system()`, making behavior highly environment-specific; the pool file format is raw binary `struct kvp_record` arrays, so struct layout compatibility matters.

## `sources/bpf-next/tools/hv/hv_set_ifconfig.sh`
- Applies network configuration prepared by `hv_kvp_daemon`. It augments the `ifcfg-*` file, copies it into `/etc/sysconfig/network-scripts/`, derives a NetworkManager keyfile from the second argument, and cycles the interface with `ifdown/ifup`.
- Integration role: last-mile distro hook for `KVP_OP_SET_IP_INFO`; daemon writes config artifacts, this script performs activation. It assumes RHEL-style paths and NetworkManager keyfiles in `/etc/NetworkManager/system-connections/`.
- Risks/study notes: arguments are unquoted and paths are interpolated directly, so whitespace/shell-metacharacter safety is weak. Interface extraction with `awk -F - '{ print $2 }'` depends on the keyfile naming convention produced by the daemon.

## `sources/bpf-next/tools/hv/hv_vss_daemon.c`
- Hyper-V Volume Shadow Copy Service guest agent. It registers with `/dev/vmbus/hv_vss`, negotiates kernel module version, and services `FREEZE`, `THAW`, and `HOT_BACKUP` operations by freezing/thawing local filesystems.
- Important symbols: `vss_do_freeze()`, `is_dev_loop()`, `vss_operate()`, `fs_frozen`, and the handshake/reopen loop in `main()`. Dependencies are `/proc/mounts`, `/sys/dev/block`, `FIFREEZE/FITHAW`, and `linux/hyperv.h`.
- Risks/study notes: the file is careful not to syslog inside the actual freeze path to avoid disk writes on frozen filesystems. It skips read-only, `vfat`, and loop-backed mounts, and it thaws everything on error before logging.

## `sources/bpf-next/tools/hv/vmbus_bufring.c`
- Userspace implementation of Hyper-V VMBus ring-buffer TX/RX primitives. It mmaps a double ring area, reserves write space atomically, copies channel packets with wraparound handling, and advances indices with explicit barriers.
- Important symbols: `vmbus_uio_map()`, `vmbus_br_setup()`, `vmbus_txbr_write()`, `rte_vmbus_chan_send()`, `vmbus_rxbr_peek()`, `vmbus_rxbr_read()`, and `rte_vmbus_chan_recv_raw()`. Dependencies are the packed layouts and helpers declared in `vmbus_bufring.h`.
- Risks/study notes: concurrency and memory ordering are the core of this file; study it together with the header’s struct layouts. The code uses hand-rolled atomics and x86-specific barrier/compare-exchange sequences.

## `sources/bpf-next/tools/hv/vmbus_bufring.h`
- Shared ABI/layout header for the userspace VMBus ring implementation. It defines packed channel packet headers, IC negotiation headers, the `vmbus_bufring` shared-memory layout, and small inline availability helpers.
- Important symbols: `struct vmbus_bufring`, `struct vmbus_br`, `struct vmbus_chanpkt_hdr`, `struct icmsg_hdr`, `ICMSG_NEGOTIATE_PKT_SIZE()`, `vmbus_br_availwrite()`, and `vmbus_br_availread()`.
- Study note: this header is the binary contract between the UIO-mapped memory region and `hv_fcopy_uio_daemon`. Any padding/layout mismatch would break ring parsing.

## `sources/bpf-next/tools/iio/Makefile`
- Builds the three IIO userspace tools: `iio_event_monitor`, `lsiio`, and `iio_generic_buffer`. Like the GPIO Makefile, it symlinks selected UAPI headers into `$(OUTPUT)include/linux/iio` and drives per-target sub-builds through `tools/build/Makefile.include`.
- Important configuration: `prepare` links `buffer.h`, `events.h`, and `types.h`; `iio_utils` is a shared intermediate object for all three binaries. `bindir` defaults to `/usr/bin`.
- Integration note: build-time dependency on generated UAPI headers is explicit, and runtime dependencies are sysfs plus `/dev/iio:*` char devices.

## `sources/bpf-next/tools/iio/iio_event_monitor.c`
- Listens for IIO events and pretty-prints decoded event metadata. It can auto-enable all available sysfs event knobs, opens the device char node, requests an event fd via `IIO_GET_EVENT_FD_IOCTL`, then reads `struct iio_event_data`.
- Important symbols: the static lookup tables for channel type/modifier/event/direction names, `event_is_known()`, `print_event()`, and `enable_events()`. Dependencies are `iio_utils.h`, `/sys/bus/iio/devices/.../events`, and the IIO events/types UAPI.
- Risks/study notes: `event_is_known()` is deliberately defensive and rejects unknown enum values before formatting. Auto-enable mode mutates sysfs state and then tries to restore it on exit.

## `sources/bpf-next/tools/iio/iio_generic_buffer.c`
- General IIO buffer reader and sample decoder. It discovers enabled channels, optionally auto-enables them, selects/configures a trigger and buffer length, gets a per-buffer fd via `IIO_BUFFER_GET_FD_IOCTL`, then decodes each scan according to channel type metadata.
- Important symbols: `size_from_channelarray()`, `print{1,2,4,8}byte()`, `process_scan()`, `enable_disable_all_channels()`, `cleanup()`, and the main trigger/buffer setup flow. Dependencies are `iio_utils.h`, `/sys/bus/iio/devices`, `/dev/iio:deviceN`, and `linux/iio/buffer.h`.
- Risks/study notes: scan alignment/padding logic is central; it computes per-channel offsets and end padding so each sample matches kernel buffer layout. Cleanup paths matter because this tool mutates triggers, channel enables, and buffer enable state.

## `sources/bpf-next/tools/iio/iio_utils.c`
- Shared support library for the IIO tools. It discovers devices/triggers in sysfs, parses channel metadata from scan element files, reads scale/offset/type attributes, and provides typed sysfs read/write helpers.
- Important symbols: `iio_dir`, `iioutils_break_up_name()`, `iioutils_get_type()`, `build_channel_array()`, `find_type_by_name()`, and the `_write_sysfs_*`/`read_sysfs_*` helpers. Dependencies are the sysfs naming conventions under `/sys/bus/iio/devices`.
- Risks/study notes: this file encodes a lot of IIO sysfs conventions, so it is the study entry point for understanding the higher-level IIO tools. Matching both specific and generic channel names is a recurring pattern.

## `sources/bpf-next/tools/iio/iio_utils.h`
- Public header for the IIO helper library. It defines `struct iio_channel_info`, path-format macros, `IIO_MAX_NAME_LENGTH`, and prototypes for channel discovery and sysfs access helpers.
- Important symbols: `FORMAT_SCAN_ELEMENTS_DIR`, `FORMAT_EVENTS_DIR`, `FORMAT_TYPE_FILE`, `iioutils_check_suffix()`, and the `iio_channel_info` fields used by `iio_generic_buffer.c`.
- Study note: this header captures the metadata contract between sysfs parsing and sample decoding.

## `sources/bpf-next/tools/iio/lsiio.c`
- Discovery tool that lists IIO devices and triggers, with optional per-device channel dumping at higher verbosity. It scans `iio_dir`, reads each device/trigger `name`, and formats a simple inventory view.
- Important symbols: `verblevel`, `dump_one_device()`, `dump_one_trigger()`, `dump_channels()`, and local `check_prefix()/check_postfix()`. It depends on the `iio_utils` read helpers and sysfs directory layout.
- Study note: this is the least stateful IIO tool and a good orientation entry point before reading the buffer/event tools.

## `sources/bpf-next/tools/include/asm-generic/atomic-gcc.h`
- Generic fallback atomic implementation for tools builds using GCC builtins. It provides `atomic_read/set/inc/dec_and_test`, `atomic_cmpxchg`, and bit test/set/clear helpers when arch-specific headers are not selected.
- Important symbols: `ATOMIC_INIT`, `cmpxchg`, `test_and_set_bit()`, and `test_and_clear_bit()`. Dependencies are `<linux/compiler.h>`, `<linux/types.h>`, and `<linux/bitops.h>`.
- Risks/study notes: ordering semantics come from `__sync_*` builtins, not the full kernel atomic API surface. This header is foundational for tools code that reuses kernel-style atomics outside the kernel.

## `sources/bpf-next/tools/include/asm-generic/barrier.h`
- Minimal generic memory-barrier definitions for tools code. It maps `mb/rmb/wmb` to `barrier()` when no arch-specific implementation is provided.
- Integration role: included through `tools/include/asm/barrier.h` as a fallback. It keeps low-level tool code buildable on simple or unsupported architectures.
- Study note: this is intentionally weaker/smaller than full kernel barrier machinery.

## `sources/bpf-next/tools/include/asm-generic/bitops.h`
- Aggregates generic bitops pieces for tools builds. It pulls in `__ffs`, `__ffz`, `fls`, `__fls`, `fls64`, hweight, and atomic/non-atomic bit operations.
- Important dependency: it errors unless included via `<linux/bitops.h>`, preserving include discipline. This mirrors the kernel’s layered bitops structure in userspace.
- Study note: use this as the hub when following the bit-manipulation fallback stack.

## `sources/bpf-next/tools/include/asm-generic/bitops/__ffs.h`
- Implements `__ffs(unsigned long)` for tools code: find the first set bit in a nonzero word. It conditionally handles 64-bit `long` and then narrows with fixed masks.
- Integration role: consumed by higher-level bitops helpers through `asm-generic/bitops.h`.
- Risk/study note: behavior is undefined for zero input, matching kernel conventions.

## `sources/bpf-next/tools/include/asm-generic/bitops/__ffz.h`
- Tiny wrapper defining `ffz(x)` as `__ffs(~(x))`. It provides “find first zero bit” on a word.
- Integration role: depends entirely on `__ffs` and inherits its nonzero-precondition style (`~0UL` is invalid input).
- Study note: this is one of several small kernel-compatibility shims copied into tools.

## `sources/bpf-next/tools/include/asm-generic/bitops/__fls.h`
- Implements `generic___fls()` and maps `__fls()` to it when the arch does not override it. It finds the most significant set bit in a nonzero `unsigned long`.
- Important configuration: branches on `BITS_PER_LONG` to handle 32- vs 64-bit word sizes. Depends on `<asm/types.h>`.
- Risk/study note: undefined for zero input, again matching kernel semantics.

## `sources/bpf-next/tools/include/asm-generic/bitops/arch_hweight.h`
- Arch hook layer for population-count helpers. In this tools copy, each `__arch_hweight*` function simply delegates to the software implementation `__sw_hweight*`.
- Integration role: lets `hweight.h` expose compile-time/runtime popcount APIs without needing true arch assembly.
- Study note: it exists to preserve the kernel header split more than to optimize.

## `sources/bpf-next/tools/include/asm-generic/bitops/atomic.h`
- Aliases `set_bit` and `clear_bit` to the test-and-set/test-and-clear versions. This is the generic atomic bitops exposure layer.
- Dependency: requires low-level `test_and_set_bit()` and `test_and_clear_bit()` from the selected atomic implementation.
- Study note: the comment makes clear this favors simplicity over x86-style constant optimization tricks.

## `sources/bpf-next/tools/include/asm-generic/bitops/const_hweight.h`
- Provides compile-time and mixed compile-time/runtime hweight macros for 8/16/32/64-bit quantities. `hweight*()` dispatches between constant-expression expansions and `__arch_hweight*()`.
- Important symbols: `__const_hweight*`, `HWEIGHT*`, and `HWEIGHT(w)`. Dependencies include `BUILD_BUG_ON_ZERO` for constant-only variants.
- Study note: this is a canonical kernel metaprogramming header adapted for tools.

## `sources/bpf-next/tools/include/asm-generic/bitops/fls.h`
- Implements `generic_fls(unsigned int)` and maps `fls()` to it if the architecture does not override. It returns 0 for input 0 and otherwise a 1-based position of the most significant set bit.
- Integration role: used by generic bitops and by `fls64()` on 32-bit builds.
- Study note: unlike `__fls`, this one defines behavior for zero.

## `sources/bpf-next/tools/include/asm-generic/bitops/fls64.h`
- 64-bit `fls64()` wrapper with separate 32-bit and 64-bit `long` implementations. On 64-bit builds it is just `__fls(x) + 1`, on 32-bit it splits the high word first.
- Dependency: relies on `BITS_PER_LONG`, `fls()`, and `__fls()`.
- Study note: a small but important portability shim for tools code that wants kernel-like bit APIs.

## `sources/bpf-next/tools/include/asm-generic/bitops/hweight.h`
- Thin include wrapper that assembles the hweight interface from `arch_hweight.h` and `const_hweight.h`.
- Integration role: provides the expected kernel header surface to `linux/bitops.h`.
- Study note: no logic here; it is purely organizational.

## `sources/bpf-next/tools/include/asm-generic/bitops/non-atomic.h`
- Non-atomic bit manipulation primitives for plain memory. It provides `___set_bit`, `___clear_bit`, `___change_bit`, the non-atomic test-and-* variants, and `_test_bit`.
- Important dependency: uses `BIT_MASK`, `BIT_WORD`, and `BITS_PER_LONG` from the tools `linux/bits.h` stack.
- Risk/study note: comments repeatedly warn these operations can race and be reordered; callers need external locking.

## `sources/bpf-next/tools/include/asm-generic/bitsperlong.h`
- Defines `BITS_PER_LONG` for tools builds by comparing compiler-provided long width with UAPI `__BITS_PER_LONG`. Also provides `BITS_PER_LONG_LONG` and `small_const_nbits()`.
- Integration role: foundational header for many bit and bitmap helpers. It catches architecture/config mismatches with a compile-time `#error`.
- Study note: this is a pure compile-time consistency layer.

## `sources/bpf-next/tools/include/asm-generic/hugetlb_encode.h`
- Defines the common hugepage-size encoding used in syscall flags. It gives the shift/mask plus fixed encodings for sizes from 16KB to 16GB.
- Integration role: reusable constant header for tools code that needs to construct hugetlb-related flags.
- Study note: no code, just ABI constants.

## `sources/bpf-next/tools/include/asm-generic/io.h`
- Generic MMIO access layer for tools builds. It supplies raw/native-endian and little-endian `read{b,w,l,q}` / `write{b,w,l,q}` accessors, relaxed variants, repeated accessors, and lightweight barrier hooks.
- Important symbols: `__raw_read*`, `read*`, `write*`, `__io_*` hooks, and logging stubs. Dependencies are `<asm/barrier.h>`, `<asm/byteorder.h>`, and kernel-style type annotations/macros.
- Risks/study notes: this is ABI-sensitive low-level code meant to mimic kernel IO semantics in userspace support code. Ordering defaults are conservative only when arch hooks exist; otherwise they collapse to compiler barriers.

## `sources/bpf-next/tools/include/asm/alternative.h`
- Tools-side stub for the kernel `ALTERNATIVE` machinery. On `s390x` assembly it defines a no-op macro body; elsewhere it simply disables the mechanism with `#define ALTERNATIVE #`.
- Integration role: lets some copied kernel assembly build without real runtime patching support.
- Study note: intentionally incomplete by design.

## `sources/bpf-next/tools/include/asm/atomic.h`
- Architecture selection wrapper for atomics. It uses `arch/x86/include/asm/atomic.h` on x86/x86_64 and otherwise falls back to `asm-generic/atomic-gcc.h`.
- Integration role: standard entry point for `tools/include/linux/atomic.h`.
- Study note: portability behavior is explicit and narrow.

## `sources/bpf-next/tools/include/asm/barrier.h`
- Architecture selection wrapper for barrier primitives with a generic fallback. It then defines fallback `smp_rmb/smp_wmb/smp_mb`, plus release/acquire convenience macros if the arch did not provide them.
- Important symbols: `smp_store_release()` and `smp_load_acquire()`. Dependencies are many arch include paths and generic barrier fallback.
- Study note: this is the main place where tools code gets portable ordering semantics.

## `sources/bpf-next/tools/include/asm/bug.h`
- Lightweight warning/assertion macros for tools. It implements `WARN`, `WARN_ON`, `WARN_ON_ONCE`, and `WARN_ONCE` by printing to `stderr`.
- Integration role: diagnostic surface for copied kernel-style code that expects these macros.
- Risk/study note: unlike kernel WARN, this has no stack dump or rate-limited infrastructure.

## `sources/bpf-next/tools/include/asm/export.h`
- Stub header defining `EXPORT_SYMBOL` and `EXPORT_SYMBOL_GPL` as empty macros.
- Integration role: allows copied kernel C files to compile in userspace without symbol export machinery.
- Study note: pure compatibility placeholder.

## `sources/bpf-next/tools/include/asm/io.h`
- Architecture selection wrapper for MMIO helpers. It chooses x86-specific `arch/x86/include/asm/io.h` on x86/x86_64 and otherwise uses `asm-generic/io.h`.
- Integration role: standard include point for tools code using kernel-style IO accessors.
- Study note: behavior depends heavily on target architecture.

## `sources/bpf-next/tools/include/asm/rwonce.h`
- Empty file.
- Integration role: placeholder so includes of `<asm/rwonce.h>` resolve in tools builds.
- Risk/study note: any code expecting real `READ_ONCE/WRITE_ONCE` arch helpers must get them from other headers.

## `sources/bpf-next/tools/include/asm/sections.h`
- Empty compatibility header with include guards.
- Integration role: satisfies kernel-style includes in copied code.
- Study note: no section annotations or symbols are exposed here.

## `sources/bpf-next/tools/include/asm/timex.h`
- Minimal timing shim for tools. It defines `cycles_t` as `clock_t` and `get_cycles()` as `clock()`.
- Integration role: enough for userspace helpers/tests that want a kernel-like cycle API without true CPU cycle counters.
- Risk/study note: semantics are coarse and process/implementation-dependent compared with real cycle counters.

## `sources/bpf-next/tools/include/generated/asm-offsets.h`
- Empty generated-header placeholder.
- Integration role: keeps include paths valid for code copied from kernel builds that normally consume generated offsets.
- Study note: if a copied source actually relies on concrete offsets, this stub would be insufficient.

## `sources/bpf-next/tools/include/generated/asm/cpucap-defs.h`
- Empty generated-header placeholder.
- Integration role: satisfies includes for arch capability definitions in tools contexts.
- Study note: currently contributes no symbols.

## `sources/bpf-next/tools/include/generated/asm/sysreg-defs.h`
- Empty generated-header placeholder.
- Integration role: satisfies includes expecting generated system-register definitions.
- Study note: currently a no-op stub.

## `sources/bpf-next/tools/include/io_uring/mini_liburing.h`
- Single-header miniature `liburing`-style wrapper around the raw `io_uring` syscalls and mmap layout. It covers queue setup/teardown, SQE acquisition, submission, CQE waiting, buffer registration, and a few SQE prep helpers (`URING_CMD`, `SEND`, `SEND_ZC`).
- Important symbols: `struct io_uring`, `io_uring_mmap()`, `io_uring_queue_init*()`, `io_uring_get_sqe()`, `io_uring_submit()`, `io_uring_wait_cqe()`, and `io_uring_cqe_seen()`. Dependencies are `<linux/io_uring.h>`, `syscall(__NR_io_uring_*)`, and memory barriers.
- Risks/study notes: this is intentionally incomplete versus full liburing and assumes the kernel UAPI layout directly. Pointer arithmetic is done on `void *`, which relies on GNU C behavior.

## `sources/bpf-next/tools/include/linux/align.h`
- Small alignment helper header exposing `ALIGN`, `ALIGN_DOWN`, and `IS_ALIGNED`.
- Integration role: used broadly by tools-side kernel helpers and copied code.
- Study note: depends on UAPI `const.h` macros for the underlying implementation.

## `sources/bpf-next/tools/include/linux/args.h`
- Variadic macro utilities for counting arguments and concatenating tokens. `COUNT_ARGS()` supports up to 15 effective arguments.
- Integration role: compile-time metaprogramming support for other tools headers/macros.
- Study note: pure preprocessor utility layer.

## `sources/bpf-next/tools/include/linux/arm-smccc.h`
- Constant definitions for the ARM SMC Calling Convention in tools builds. It provides owner/type/function encoding macros, version constants, standard call IDs, KVM vendor-hyp call IDs, TRNG IDs, and return codes.
- Important symbols: `ARM_SMCCC_CALL_VAL()`, `ARM_SMCCC_VERSION_*`, `ARM_SMCCC_VENDOR_HYP_UID_KVM_*`, and `SMCCC_RET_*`.
- Study note: no executable code, but this is ABI-heavy and must match the published Arm SMCCC spec.

## `sources/bpf-next/tools/include/linux/atomic.h`
- Userspace-facing wrapper around the selected `asm/atomic.h`, with a few extra helpers. It adds `atomic_try_cmpxchg()` and `atomic_inc_unless_negative()`, and normalizes relaxed/release names when missing.
- Integration role: kernel-style atomic API surface for tools code.
- Study note: `atomic_long_set()` is only declared here, not defined in the visible subset.

## `sources/bpf-next/tools/include/linux/bitfield.h`
- Kernel-style compile-time-checked bitfield helpers for tools builds. It provides `FIELD_{MAX,FIT,PREP,GET}` plus endian-aware typed encode/replace/get helpers generated by macros.
- Important symbols: `__bf_shf`, `__BF_FIELD_CHECK`, `field_multiplier()`, `field_mask()`, and the `u8/u16/u32/u64`, `le*`, `be*` helper families.
- Risks/study notes: heavy use of compile-time assertions means type/mask misuse fails at build time rather than runtime. This is a dense macro header worth studying alongside call sites.

## `sources/bpf-next/tools/include/linux/bitmap.h`
- Bitmap utility layer for tools code, mirroring kernel bitmap helpers. It declares bulk ops (`__bitmap_*`) and defines many optimized inline wrappers for zero/fill/copy/weight/or/and/subset/set/clear/xor plus allocation helpers.
- Important symbols: `DECLARE_BITMAP`, `bitmap_size()`, `bitmap_zero()`, `bitmap_set()`, `bitmap_alloc()/bitmap_zalloc()`, and `bitmap_scnprintf()`. Dependencies include `linux/bitops.h`, `linux/find.h`, and `linux/align.h`.
- Study note: many fast paths key off `small_const_nbits()`, so behavior differs significantly for compile-time-small vs general bitmaps.

## `sources/bpf-next/tools/include/linux/bitops.h`
- Main tools-side bitops entry point. It defines size/count macros, exposes `__set_bit`/`test_bit` wrappers around generic helpers, includes the asm-generic bitops stack, and adds convenience iteration/macros like `for_each_set_bit`.
- Important symbols: `BITS_TO_LONGS`, `hweight_long()`, `fls_long()`, `rol32()`, and `sign_extend64()`.
- Integration role: foundational header for most low-level copied kernel code in tools.

## `sources/bpf-next/tools/include/linux/bits.h`
- Core bit constant/mask helpers for tools. It defines `BIT_MASK`, `BIT_WORD`, `BITS_PER_BYTE`, and typed `GENMASK*`/`BIT_U*` macros with build-time validation when compiling C.
- Important symbols: `GENMASK_TYPE`, `BIT_TYPE`, and `GENMASK_INPUT_CHECK`. Dependencies are `vdso/bits.h`, UAPI bits, and `linux/build_bug.h`.
- Study note: this header underpins much of the bitfield/bitmap infrastructure above.

## `sources/bpf-next/tools/include/linux/btf_ids.h`
- BTF ID declaration machinery for tools builds that may include copied kernel tracing/network code. Under `CONFIG_DEBUG_INFO_BTF`, it uses inline assembly to place zero-filled placeholders into `.BTF_ids` for later resolution by `resolve_btfids`; otherwise it falls back to dummy arrays/structs.
- Important symbols: `BTF_ID`, `BTF_ID_LIST`, `BTF_SET_START/END`, `struct btf_id_set`, and the enum blocks for socket/tracing type IDs.
- Risks/study notes: this is tightly coupled to the external `resolve_btfids` tool and section layout conventions. It is build-system ABI, not runtime logic.

## `sources/bpf-next/tools/include/linux/bug.h`
- Very small build-bug helper defining `BUILD_BUG_ON_ZERO(e)` as an invalid bitfield-width trick.
- Integration role: compatibility shim for code using the older/smaller bug macro surface.
- Study note: newer compile-time assertion helpers live in `linux/build_bug.h`.

## `sources/bpf-next/tools/include/linux/build_bug.h`
- Broader compile-time assertion header. It defines `BUILD_BUG_ON*`, `BUILD_BUG()`, `static_assert` wrapping, and `ASSERT_STRUCT_OFFSET()`.
- Important symbols: `BUILD_BUG_ON_MSG`, `BUILD_BUG_ON_NOT_POWER_OF_2`, and `BUILD_BUG_ON_INVALID`.
- Integration role: central metaprogramming safety layer used by bitfield and other low-level helpers.

## `sources/bpf-next/tools/include/linux/cache.h`
- Defines cacheline constants for tools code: `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`, and `SMP_CACHE_BYTES`.
- Integration role: small compatibility header for copied kernel code that sizes/aligned structures around cache lines.
- Study note: values are fixed constants here, not architecture-tuned runtime values.

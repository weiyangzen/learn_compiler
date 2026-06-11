## `sources/bpf-next/include/linux/serial_core.h`
- Purpose: primary serial/UART core contract between tty/console infrastructure and low-level UART drivers; defines driver vtable, per-port state, console/earlycon helpers, tx/rx helpers, PM states, and registration APIs.
- Important symbols: `struct uart_ops` is the required low-level callback surface; `struct uart_port` is the central per-port object with MMIO/PIO accessors, modem control, RS485/ISO7816 state, locks, flags/status, and console attachment; `struct uart_driver` and `struct uart_state` bind ports to tty core.
- Configuration/dependencies: behavior changes under `CONFIG_SERIAL_CORE_CONSOLE`, `CONFIG_CONSOLE_POLL`, `CONFIG_SERIAL_EARLYCON`, and `CONFIG_MAGIC_SYSRQ_SERIAL`; relies on tty, console, spinlock, sysrq, and UAPI serial flag definitions.
- Integration role: low-level drivers populate `uart_ops`/`uart_port`, register via `uart_register_driver()` and `uart_add_one_port()`, use helpers like `uart_port_tx*()`, `uart_handle_cts_change()`, `uart_insert_char()`, and earlycon declaration macros.
- Risks: heavy lock/IRQ discipline is encoded in comments and wrappers; direct mutation of `up->cons`, `flags`, or `status` outside documented locking rules is unsafe; macro-based tx helpers assume `port->state`/FIFO are valid and can stop TX automatically unless `UART_TX_NOSTOP` is used.
- Study notes: the nbcon-aware lock wrappers are a notable detail; they extend the raw spinlock with console device acquisition, so any driver bypassing `uart_port_lock*()` may miss console synchronization.

## `sources/bpf-next/include/linux/serial_s3c.h`
- Purpose: register layout and bit definitions for Samsung S3C/S5P-family UART hardware, plus a small per-machine configuration struct.
- Important symbols: register offsets like `S3C2410_UCON`, `UFCON`, `UFSTAT`; SoC-specific clock select, FIFO trigger, status, and interrupt bits; `struct s3c2410_uartcfg` supplies platform defaults such as `ucon`, `ulcon`, `ufcon`, `clk_sel`, and `uart_flags`.
- Dependencies/configuration: includes `linux/serial_core.h` for `upf_t`; many macros are SoC-generation-specific (`S3C2410`, `S3C2440`, `S3C64XX`, `S5PV210`, Apple S5L variants), so callers must select the right bitfields per compatible hardware.
- Integration role: consumed by Samsung serial drivers and board/platform setup code to program line control, clock source, FIFO policy, AFC, and interrupt mode.
- Risks: register meanings overlap across SoC families but differ in width/bit placement; mixing `UFSTAT`/`UCON` macros across generations would silently misprogram hardware.
- Study notes: this header is purely declarative; actual behavior depends on driver logic choosing the right defaults and interpreting status masks correctly.

## `sources/bpf-next/include/linux/serial_sci.h`
- Purpose: generic platform description header for SuperH SCI/SCIF/HSCIF serial variants.
- Important symbols: `SCSCR_*` control bits; regtype enum `SCIx_*_REGTYPE` describing hardware register layout families; `struct plat_sci_port` carrying per-port type, `upf_t` flags, sampling rate, initial `scscr`, optional `regtype`, and `ops`.
- Dependencies/configuration: depends on `serial_core.h` and `sh_dma.h`; `struct plat_sci_port_ops` exposes `init_pins()` for platform pinmux/pad setup tied to termios `cflag`.
- Integration role: board/platform data handed to SCI-family drivers so one driver can support multiple register maps and initialization policies.
- Risks: wrong `regtype` or `sampling_rate` will break register interpretation or baud generation; the API is platform-data-oriented and thus sensitive to stale board definitions.
- Study notes: the header is minimal but important for separating generic SCI logic from SoC-specific pin/control setup.

## `sources/bpf-next/include/linux/serio.h`
- Purpose: core API for Linux serio ports/drivers, used by PS/2-style input transport layers.
- Important symbols: `struct serio` models a port with write/open/start callbacks, hierarchy links, driver binding state, and device core integration; `struct serio_driver` defines `interrupt`, `connect`, `reconnect`, `disconnect`, and wakeup hooks.
- Dependencies/configuration: ties into the device model (`struct device`, `struct device_driver`), locking (`spinlock_t`, `mutex`), and UAPI serio IDs from `<uapi/linux/serio.h>`.
- Integration role: bus core exposes registration helpers for ports and drivers, interrupt delivery via `serio_interrupt()`, and convenience macros like `module_serio_driver()`.
- Risks: `serio->drv` is explicitly shared with interrupt context and must be protected by both `drv_mutex` and `lock`; parent/child hierarchy implies nontrivial teardown ordering.
- Study notes: the header makes the bus layering clear: port drivers implement transport, serio drivers implement device protocol on top.

## `sources/bpf-next/include/linux/set_memory.h`
- Purpose: architecture abstraction for changing page permissions, direct-map validity, x86 MCE nospec state, and memory-encryption state.
- Important symbols: `set_memory_ro/rw/x/nx()`, composite `set_memory_rox()`, direct-map helpers, `set_mce_nospec()/clear_mce_nospec()`, and `set_memory_encrypted()/decrypted()`.
- Configuration/dependencies: most functionality is gated by `CONFIG_ARCH_HAS_SET_MEMORY`, `CONFIG_ARCH_HAS_SET_DIRECT_MAP`, `CONFIG_X86_64`, and `CONFIG_ARCH_HAS_MEM_ENCRYPT`; otherwise no-op stubs are provided.
- Integration role: callers can use a uniform API without scattering arch ifdefs; architectures override via `<asm/set_memory.h>`.
- Risks: many helpers silently succeed with stubbed `0` returns on unsupported architectures, so callers must understand when operations are real versus compatibility no-ops.
- Study notes: `can_set_direct_map()` is a second-level capability check even when direct-map support exists, reflecting boot-time disable paths.

## `sources/bpf-next/include/linux/sfp.h`
- Purpose: SFP/SFF module identification, diagnostics, capability parsing, and upstream bus API for pluggable optics/copper modules.
- Important symbols: packed EEPROM layouts `struct sfp_eeprom_base`, `sfp_eeprom_ext`, `sfp_eeprom_id`, `sfp_diag`; large enums for SFF-8024 IDs, connectors, encodings, EEPROM offsets, diagnostics bits; `struct sfp_module_caps`; `struct sfp_upstream_ops`.
- Dependencies/configuration: depends on PHY/ethtool networking types and endian-bitfield layout macros; runtime API is gated by `CONFIG_SFP`, with `-EOPNOTSUPP`/`NULL` stubs otherwise.
- Integration role: SFP socket drivers expose an `sfp_bus`; upstream MAC/PHY drivers attach with `sfp_bus_add_upstream()`, receive module lifecycle callbacks, and query EEPROM/capabilities through exported helpers.
- Risks: ABI-sensitive packed structs and endian-specific bitfields must match SFF layouts exactly; consumers must not treat `may_have_phy` as definitive presence of a PHY.
- Study notes: this header mixes raw wire-format definitions with higher-level bus operations, so it is both a binary layout contract and a subsystem integration surface.

## `sources/bpf-next/include/linux/sh_clk.h`
- Purpose: legacy SuperH clock framework definitions, clock object model, registration helpers, and common constructor macros for MSTP/divider clocks.
- Important symbols: `struct clk`, `struct sh_clk_ops`, `struct clk_mapping`, divider helpers/tables, registration functions (`clk_register`, `sh_clk_mstp_register`, `sh_clk_div4_register`, `sh_clk_div6_register`, `sh_clk_fsidiv_register`), and convenience macros `SH_CLK_MSTP*`, `SH_CLK_DIV4`, `SH_CLK_DIV6*`.
- Dependencies/configuration: tied to SH-specific legacy clock code and `CONFIG_SH_CLK_CPG_LEGACY`; integrates with generic `linux/clk.h`, cpufreq tables, and MMIO mappings.
- Integration role: platform clock definitions instantiate `struct clk` arrays using the macros, then register them into the SH clock tree and rate-propagation logic.
- Risks: this is a non-generic clock framework with manual parent tables, register widths, and usecounts; incorrect access-size flags or divider metadata can corrupt hardware state.
- Study notes: the header shows old pre-common-clk design patterns, including mutable public `struct clk` fields and macro-based static initializers.

## `sources/bpf-next/include/linux/sh_dma.h`
- Purpose: platform data definitions for the SuperH DMAEngine driver.
- Important symbols: `struct sh_dmae_slave`, `sh_dmae_slave_config`, `sh_dmae_channel`, `sh_dmae_pdata`; hardware bit constants for `DMAOR`, source/destination address modes, request select, and `CHCR`.
- Dependencies/configuration: depends on dmaengine core and the shared `shdma-base.h`; platform code describes slave mappings, channel register offsets, transfer-size bit encodings, and controller quirks via `sh_dmae_pdata`.
- Integration role: board/SoC code feeds these descriptions into the SH DMAE driver so generic code can configure per-channel CHCR/DMARS state.
- Risks: the pdata contains many hardware-layout booleans (`no_dmars`, `chclr_present`, `slave_only`); mismatches will break channel setup or reset behavior in subtle ways.
- Study notes: this file is mostly static hardware metadata; actual descriptor handling lives in the shared SHDMA base and concrete driver code.

## `sources/bpf-next/include/linux/sh_eth.h`
- Purpose: platform data for SuperH Ethernet MAC drivers.
- Important symbols: `struct sh_eth_plat_data` with PHY address/IRQ, `phy_interface_t`, MDIO gate callback, MAC address, and link polarity flags.
- Dependencies/configuration: depends on PHY layer and Ethernet address size constants.
- Integration role: platform code provides PHY topology and optional MDIO gating to the MAC driver.
- Risks: platform-data ABI is minimal and board-specific; wrong `phy_interface` or active-low link flags would manifest as broken negotiation or inverted link detection.
- Study notes: this header predates device-tree-centric descriptions and is purely a board wiring contract.

## `sources/bpf-next/include/linux/sh_intc.h`
- Purpose: descriptor language and registration API for SuperH interrupt controllers.
- Important symbols: IRQ/event conversion macros `evt2irq()`/`irq2evt()`, descriptor structs (`intc_vect`, `intc_group`, `intc_mask_reg`, `intc_prio_reg`, `intc_sense_reg`, `intc_subgroup`, `intc_desc`), and helper macros `INTC_VECT`, `INTC_GROUP`, `INTC_HW_DESC`, `DECLARE_INTC_DESC*`.
- Dependencies/configuration: size and behavior depend on `CONFIG_SUPERH`, `CONFIG_CPU_HAS_INTEVT`, `CONFIG_INTC_BALANCING`, `CONFIG_SMP`, and `CONFIG_INTC_USERIMASK`.
- Integration role: platform interrupt controllers are described declaratively, then registered with `register_intc_controller()`; runtime helpers support priority changes and enum-to-IRQ lookup.
- Risks: descriptor arrays encode raw register addresses, field widths, and enum ordering; mistakes are data-driven and likely hard to debug because the framework assumes tables are correct.
- Study notes: `_INTC_SIZEOF_OR_ZERO`/`_INTC_ARRAY` use `_Generic` to tolerate `NULL` array arguments in macro-built descriptors.

## `sources/bpf-next/include/linux/sh_timer.h`
- Purpose: tiny platform configuration header for SH timer drivers.
- Important symbols: `struct sh_timer_config` containing only `channels_mask`.
- Dependencies/configuration: none beyond basic C types; intended for platform data.
- Integration role: board/SoC code advertises which timer channels exist or should be enabled.
- Risks: minimal API means semantics are entirely implicit in consumers.
- Study notes: this is a pure configuration carrier, not a subsystem interface.

## `sources/bpf-next/include/linux/shdma-base.h`
- Purpose: shared base abstractions for SH-family DMAEngine drivers.
- Important symbols: PM state enum `shdma_pm_state`; embedded object contracts `struct shdma_slave`, `shdma_desc`, `shdma_chan`, `shdma_dev`; driver vtable `struct shdma_ops`; lifecycle helpers `shdma_init()`, `shdma_chan_probe()`, `shdma_request_irq()`, `shdma_cleanup()`.
- Dependencies/configuration: builds on dmaengine core and is optionally filter-capable under `CONFIG_SH_DMAE_BASE`.
- Integration role: concrete SH DMA drivers embed these structs and implement `shdma_ops` so generic queueing, channel management, and IRQ plumbing can be shared.
- Risks: comments explicitly require embedding rather than standalone use; misuse of atomic-context callbacks (`desc_setup`, `start_xfer`, `chan_irq`) can violate locking/sleeping assumptions.
- Study notes: `struct shdma_desc` stores both dmaengine-facing `async_tx` and SH-specific bookkeeping (`chunks`, `mark`, `cyclic`, `partial`), showing where generic and hardware-specific layers meet.

## `sources/bpf-next/include/linux/shm.h`
- Purpose: SysV shared-memory task attachment API and per-task bookkeeping wrapper.
- Important symbols: `struct sysv_shm`, `do_shmat()`, `exit_shm()`, `shm_init_task()`.
- Dependencies/configuration: behavior is fully gated by `CONFIG_SYSVIPC`; without it, the struct is empty and helpers become stubs returning `-ENOSYS` or no-op.
- Integration role: task lifecycle code can uniformly initialize/tear down SysV SHM state regardless of config.
- Risks: callers must handle `-ENOSYS` on non-SYSVIPC kernels; the visible API hides that the task struct layout changes meaningfully with config.
- Study notes: `shm_init_task()` is the main compile-time abstraction point for task initialization.

## `sources/bpf-next/include/linux/shmem_fs.h`
- Purpose: internal tmpfs/shmem inode and superblock definitions plus cross-subsystem shmem APIs.
- Important symbols: flags `SHMEM_F_NORESERVE`, `SHMEM_F_LOCKED`, `SHMEM_F_MAPPING_FROZEN`; `struct shmem_inode_info`; `struct shmem_sb_info`; allocation/read helpers like `shmem_file_setup*()`, `shmem_get_folio()`, `shmem_read_folio_gfp()`, `shmem_truncate_range()`, `shmem_charge()`, and hugepage/quota helpers.
- Dependencies/configuration: heavily conditioned by `CONFIG_SHMEM`, `CONFIG_TRANSPARENT_HUGEPAGE`, and `CONFIG_TMPFS_QUOTA`; depends on VFS, swap, NUMA policy, xattrs, userfaultfd, and quota infrastructure.
- Integration role: exposes tmpfs internals to mm/VFS/users such as anonymous shared mappings, tmpfs files, swap accounting, hugepage policy, and quota management.
- Risks: many helpers are config stubs, and state fields like `fallocend`, `flags`, shrink/swap lists, and quota pointers are tightly coupled to mm/shmem.c invariants; `shmem_freeze()` requires exclusive inode lock.
- Study notes: `SHMEM_I()` and `shmem_file()` are key type/feature checks; `SHMEM_F_MAPPING_FROZEN` is notable because it is kernel-internal and distinct from user-visible file seals.

## `sources/bpf-next/include/linux/shrinker.h`
- Purpose: VM reclaim callback interface for slab/non-slab shrinkers, including memcg-aware deferred work tracking.
- Important symbols: `struct shrink_control`, `struct shrinker`, `struct shrinker_info(_unit)`, return sentinels `SHRINK_STOP`/`SHRINK_EMPTY`, flags `SHRINKER_NUMA_AWARE`, `SHRINKER_MEMCG_AWARE`, `SHRINKER_NONSLAB`, and lifecycle helpers `shrinker_alloc()`, `shrinker_register()`, `shrinker_free()`.
- Dependencies/configuration: uses refcount/completion/RCU; memcg and debug support extend the struct under `CONFIG_MEMCG` and `CONFIG_SHRINKER_DEBUG`.
- Integration role: cache-owning subsystems register a shrinker with `count_objects` and `scan_objects` so global or memcg reclaim can apply pressure.
- Risks: semantics distinguish “cannot determine/skip” (`0`), “empty” (`SHRINK_EMPTY`), and “deadlock blocked” (`SHRINK_STOP`); getting those wrong harms reclaim efficiency or causes reclaim loops.
- Study notes: the header documents an asynchronous refcounted teardown model, not simple unregister-and-free.

## `sources/bpf-next/include/linux/signal.h`
- Purpose: core in-kernel signal manipulation helpers, sigset operations, siginfo copy helpers, signal classification masks, and exported signal-delivery APIs.
- Important symbols: `copy_siginfo*()`, `sigaddset`/`sigdelset`/`sigismember`, bulk sigset ops (`sigorsets`, `sigandsets`, `signotset`, etc.), `init_sigpending()`, `valid_signal()`, signal default-action masks (`SIG_KERNEL_*`), `sig_fatal()`, and delivery APIs like `do_send_sig_info()` / `get_signal()`.
- Dependencies/configuration: depends on `signal_types.h`; some behavior varies with arch hooks such as `__HAVE_ARCH_SIG_BITOPS`, `__HAVE_ARCH_SIG_SETOPS`, `arch_untagged_si_addr`, `CONFIG_DYNAMIC_SIGFRAME`, and `CONFIG_PROC_FS`.
- Integration role: shared substrate for task signal state, delivery, kernel-thread signal policies, altstack save/restore, and proc/debug rendering.
- Risks: many helpers assume signal numbers are 1-based and valid; mask macros only directly target non-RT or small-RT ranges as documented; default-action classification is subtle and central to kernel signal semantics.
- Study notes: this header is mostly inline policy and bitset machinery; the long comment block is effectively the behavioral spec for default actions and job-control interactions.

## `sources/bpf-next/include/linux/signal_types.h`
- Purpose: foundational signal-related type definitions shared across kernel signal handling.
- Important symbols: `kernel_siginfo_t`, `struct sigqueue`, `sigpending`, `sigaction`, `k_sigaction`, `ksignal`, `old_sigaction`, and flag definitions `SA_IMMUTABLE`, `UAPI_SA_FLAGS`.
- Dependencies/configuration: imports UAPI signal layout via `__SIGINFO`; conditional fields depend on arch flags like `__ARCH_HAS_IRIX_SIGACTION`, `__ARCH_HAS_SA_RESTORER`, `__ARCH_HAS_KA_RESTORER`, and `CONFIG_OLD_SIGACTION`.
- Integration role: provides the concrete layouts used by signal queues, per-handler action tables, and kernel-internal delivery records.
- Risks: this is ABI-adjacent data layout; arch-specific field ordering and UAPI flag composition must remain consistent with userspace expectations.
- Study notes: `SA_IMMUTABLE` is kernel-internal and exists specifically to avoid races between sigaction changes and forced signals.

## `sources/bpf-next/include/linux/signalfd.h`
- Purpose: small bridge between signal delivery and the signalfd event mechanism.
- Important symbols: `signalfd_notify()` wakes `tsk->sighand->signalfd_wqh` when signalfd listeners exist; `signalfd_cleanup()` tears down signalfd state.
- Dependencies/configuration: enabled only under `CONFIG_SIGNALFD`; otherwise both helpers are no-ops.
- Integration role: signal-generation paths can cheaply notify signalfd listeners without depending on signalfd internals elsewhere.
- Risks: relies on `tsk->sighand` and its waitqueue being valid; stubbed no-op behavior means callers must not depend on side effects when signalfd is disabled.
- Study notes: the only runtime optimization here is `waitqueue_active()` before `wake_up()`.

## `sources/bpf-next/include/linux/simple_ring_buffer.h`
- Purpose: API and visible metadata structs for a simplified per-CPU tracing ring buffer implementation.
- Important symbols: `struct simple_buffer_page`, `struct simple_rb_per_cpu`, initialization/reservation/commit/reset/swap APIs, and MM-backed variants `simple_ring_buffer_init_mm()` / `unload_mm()`.
- Dependencies/configuration: depends on the tracing ring buffer types (`buffer_data_page`, `trace_buffer_meta`, `ring_buffer_desc`, callback struct `simple_rb_cbs`) from included ring-buffer headers.
- Integration role: callers allocate buffer pages themselves, initialize a per-CPU buffer, reserve variable-length entries with timestamps, then commit them for tracing/transport use.
- Risks: public exposure of internal page structs means callers must size allocations correctly; state machine values `UNAVAILABLE/READY/WRITING` suggest strict sequencing around reserve/commit and reader-page swaps.
- Study notes: unlike opaque kernel queues, this API makes memory-management strategy part of the contract, especially for `*_mm` loaders/unloaders.

## `sources/bpf-next/include/linux/siox.h`
- Purpose: device/driver model header for the SIOX bus.
- Important symbols: `struct siox_device` with transfer sizes, status bytes, connectivity/state counters, kernfs statistic nodes, and parent master pointer; `struct siox_driver` with `probe/remove/shutdown`, `set_data`, and `get_data`; registration helpers and `module_siox_driver()`.
- Dependencies/configuration: depends on device core; implicitly also on the missing `struct siox_master` definition from elsewhere.
- Integration role: framework-managed SIOX devices are bound to protocol drivers that translate between bus payload bytes and device-specific state.
- Risks: the header has no include guard in the snippet, so it relies on external discipline; `set_data`/`get_data` explicitly exclude the status byte from caller buffers, which is easy to misuse.
- Study notes: `siox_device_synced()` and `siox_device_connected()` are declared here, indicating drivers should query framework state rather than inspect fields directly.

## `sources/bpf-next/include/linux/siphash.h`
- Purpose: kernel API for SipHash-2-4 and HalfSipHash-based keyed hashing, with fast paths for fixed-size inputs and alignment-sensitive dispatch.
- Important symbols: `siphash_key_t`, `hsiphash_key_t`, `siphash()` / `hsiphash()`, fixed-arity helpers like `siphash_1u64()` and `hsiphash_4u32()`, zero-key check, and raw permutation macros/constants.
- Dependencies/configuration: depends on endian conversion helpers, rotation helpers, and `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` for choosing aligned vs unaligned implementations.
- Integration role: subsystems can hash attacker-controlled short inputs safely with a secret key, especially for hashtables and protocol IDs.
- Risks: comments explicitly distinguish secure SipHash2-4 from the weaker HalfSipHash/SipHash1-3 family; misuse of raw permutation macros is discouraged; aligned fast paths assume little-endian load interpretation via `__le64`/`__le32`.
- Study notes: constant-length dispatch via `__builtin_constant_p(len)` is an important performance feature visible directly in the inline wrappers.

## `sources/bpf-next/include/linux/sizes.h`
- Purpose: canonical compile-time size constants from bytes through tebibyte-scale values.
- Important symbols: `SZ_*` macros from `SZ_1` up to `SZ_128T`, with 64-bit constants using `_AC(..., ULL)`.
- Dependencies/configuration: depends only on `linux/const.h` for constant typing.
- Integration role: shared by drivers and core code to avoid ad hoc hex literals and width bugs.
- Risks: names are binary-sized powers/multiples, not decimal SI units; callers must still ensure target types are wide enough for large macros.
- Study notes: this is a pure convenience/clarity header, but it is ABI-relevant when used in register/window sizing calculations.

## `sources/bpf-next/include/linux/skb_array.h`
- Purpose: type-safe fixed-size FIFO queue for `struct sk_buff *`, implemented as a wrapper around `ptr_ring`.
- Important symbols: `struct skb_array`; produce/consume variants for normal/IRQ/BH/any context; emptiness/fullness checks; length peek helpers that include VLAN tag length; init/resize/cleanup helpers.
- Dependencies/configuration: kernel-only header depending on `ptr_ring`, `skbuff`, and VLAN helpers; allocation-facing wrappers use `alloc_hooks(...)`.
- Integration role: networking code can use a bounded skb queue with ptr_ring’s concurrency/context variants while keeping skb-specific destruction semantics.
- Risks: “fast” underscored helpers (`__skb_array_full`, `__skb_array_empty`) have extra correctness constraints around resizing and loop barriers; resize/unconsume paths will free leftover skbs through `kfree_skb`.
- Study notes: `skb_array_peek_len*()` is not just `skb->len`; it adds `VLAN_HLEN` when a tag is present, which matters for queue budgeting.

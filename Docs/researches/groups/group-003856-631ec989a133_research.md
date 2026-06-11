## `sources/bpf-next/include/trace/events/ext4.h`
- Purpose: large ext4 tracepoint header defining ftrace events for inode lifecycle, writeback, delayed allocation, mballoc, extent conversion/removal, extent-status cache, fast-commit, fsmap, shutdown, and error paths.
- Important symbols/config: `TRACE_SYSTEM ext4`; formatting helpers like `show_mballoc_flags`, `show_map_flags`, `show_mflags`, `show_extent_status`, `show_fc_reason`, `show_criteria`; many `DECLARE_EVENT_CLASS` templates reused by `DEFINE_EVENT`; `EXT4_I(inode)` exposes ext4-private inode fields in traces.
- Dependencies/integration: depends on kernel tracepoint machinery plus ext4-private structs and helpers such as `ext4_map_blocks`, `extent_status`, `ext4_extent`, `EXT4_SB()`, `ext4_ext_pblock()`, `ext4_es_status()`. This file is the user-visible tracing surface for many ext4 internals.
- Risks/study notes: trace print formats are effectively ABI for tooling; enum/string helpers must stay aligned with ext4 flag values; many events dereference deep object graphs (`inode->i_mapping`, `folio->mapping`, `handle->h_transaction`), so call sites must guarantee lifetime/nonnull invariants. Study by grouping events into inode ops, write path, allocator, extent tree, ES cache, and fast-commit telemetry.

## `sources/bpf-next/include/trace/events/f2fs.h`
- Purpose: tracepoint catalog for F2FS covering inode/file ops, truncate paths, mapping, GC, checkpointing, BIO submission, extent trees, compression, shutdown, IO statistics, and lock-latency instrumentation.
- Important symbols/config: `TRACE_SYSTEM f2fs`; extensive `TRACE_DEFINE_ENUM` coverage for segment/data/GC/checkpoint/compression states; helper renderers like `show_block_type`, `show_cpreason`, `show_extent_type`, `show_lock_name`; reusable event classes for inode, folio, BIO, discard, mmap, compression, dirty-inode sync.
- Dependencies/integration: includes `uapi/linux/f2fs.h` and uses many F2FS-private objects/macros (`F2FS_I`, `F2FS_SB`, `f2fs_io_info`, `victim_sel_policy`, `extent_info`). It exposes both VFS-facing behavior and internal policy/state transitions to tracing users.
- Risks/study notes: conditional sections like `CONFIG_F2FS_IOSTAT` change trace surface; some events depend on `folio->mapping` or `ei` being valid and use conditional trace generation to guard that; stringified checkpoint/GC reasons must match evolving enums. Study along subsystems: namespace/inode ops, writeback/IO, GC/checkpoint, extent cache, compression, observability extras.

## `sources/bpf-next/include/trace/events/fib.h`
- Purpose: single IPv4 FIB lookup tracepoint recording inputs and selected nexthop/gateway outcome.
- Important symbols/config: `TRACE_SYSTEM fib`; `fib_table_lookup` captures table id, flow keys (`flowi4_*`), TOS, scope, flags, ports for TCP/UDP, output device name, IPv4/IPv6 gateway, and lookup error.
- Dependencies/integration: uses `flowi4`, `fib_nh_common`, DSCP conversion helpers, netdevice naming, and IP address print formatters. It sits on the routing lookup hot path for debugging policy-routing and nexthop selection.
- Risks/study notes: trace output mixes IPv4 source/dest with possible IPv6 gateway storage; ports are only meaningful for TCP/UDP; string/device resolution happens at trace time. Study the `nhc` null/AF_INET/AF_INET6 branches since they define how missing routes are represented.

## `sources/bpf-next/include/trace/events/fib6.h`
- Purpose: IPv6 counterpart to `fib.h`, tracing `fib6_table_lookup` results.
- Important symbols/config: captures table id, derived error from route type, flowlabel/TCLASS, scope, flags, IPv6 src/dst, TCP/UDP ports, protocol, route type context via `fib6_result`, device name, and IPv6 gateway.
- Dependencies/integration: depends on IPv6 flow/routing structures (`flowi6`, `fib6_result`, `fib6_table`) and helpers like `flowi6_get_flowlabel`, `ip6_tclass`, `ip6_rt_type_to_error`.
- Risks/study notes: gateway handling distinguishes null entry vs populated nexthop; no explicit fallback initialization if `res->f6i != null_entry` and `res->nh == NULL`, so call-site expectations matter. Study the relation between `res->fib6_type`, printed `err`, and actual route semantics.

## `sources/bpf-next/include/trace/events/filelock.h`
- Purpose: tracepoints for POSIX locks, flock locks, and leases, exposing lock contexts, acquisition/removal, lease break/unblock, and conflict checks.
- Important symbols/config: `show_fl_flags` and `show_fl_type`; `filelock_lock` and `filelock_lease` event classes; concrete events like `posix_lock_inode`, `fcntl_setlk`, `break_lease_*`, `generic_add_lease`, `leases_conflict`.
- Dependencies/integration: depends on VFS inode/file lock structures (`file_lock`, `file_lease`, `file_lock_context`, `file_lock_core`) and inode refcounts/readcounts. It is tied directly to `fs/locks.c` style lock management.
- Risks/study notes: many fields are pointer-valued (`fl`, blocker, owner, ctx) and useful mainly for correlation, not stable identity; lock ranges/endpoints are trace-visible and user tooling may parse them. Study lock vs lease templates separately because their lifetimes and semantics differ.

## `sources/bpf-next/include/trace/events/filemap.h`
- Purpose: MM/VFS tracepoints around page-cache insertion/removal, filemap page range lookup/mapping, page faults, and writeback error sequence propagation.
- Important symbols/config: event classes `mm_filemap_op_page_cache` and `_range`; standalone events `mm_filemap_fault`, `filemap_set_wb_err`, `file_check_and_advance_wb_err`; fields focus on inode, device, folio PFN/order, offsets, and `errseq_t`.
- Dependencies/integration: uses `folio`, `address_space`, `file`, `errseq_t`, and VFS inode/superblock or `i_rdev` fallback when no superblock exists. These events bridge MM page-cache operations with filesystem identity.
- Risks/study notes: device selection intentionally falls back to `i_rdev`; offsets are reported in bytes from page indices; tracing writeback errors is ABI-relevant for debugging fsync semantics. Study together with `errseq` propagation rules and folio order handling.

## `sources/bpf-next/include/trace/events/firewire.h`
- Purpose: modern FireWire core trace surface for async request/response traffic, PHY packets, bus reset handling, self-ID parsing, and isochronous context lifecycle/queue/completion events.
- Important symbols/config: `TRACE_SYSTEM firewire`; many local header-decoding macros for async and self-ID packets; reusable event classes for outbound/inbound async and isoc operations; custom `DEFINE_EVENT_PRINT` variants to change request/response formatting.
- Dependencies/integration: depends on FireWire core types (`fw_iso_context`, `fw_iso_packet`) and constants/macros from `linux/firewire*.h` plus comments pointing to driver-local packet-definition headers. This file is tightly coupled to packet layout and bus protocol encoding.
- Risks/study notes: trace formatting embeds decoded wire protocol fields, so bitfield macros must stay exact; dynamic arrays copy packet headers/data/self-ID streams and thus reflect protocol byte layout directly; several events are conditioned on `ctx->type`. Study by protocol family: async transactions, PHY/bus reset, self-ID topology, then isochronous DMA contexts.

## `sources/bpf-next/include/trace/events/firewire_ohci.h`
- Purpose: FireWire OHCI controller-specific tracepoints for IRQ event bits and self-ID receive completion decoding.
- Important symbols/config: `irqs` prints decoded OHCI1394 interrupt causes; `self_id_complete` interprets OHCI self-ID count register, generation, timestamp, and captured packet data via local bitfield macros.
- Dependencies/integration: relies on controller-specific constants/helpers expected from `drivers/firewire/ohci.c`; uses endianness fixup path `cond_le32_to_cpu(..., has_be_header_quirk)` for hardware quirks.
- Risks/study notes: highly hardware-coupled; trace correctness depends on register layout macros and self-ID buffer sizing helper `ohci1394_self_id_count_get_size()`. Study how controller-level self-ID framing feeds the higher-level `firewire.h` topology traces.

## `sources/bpf-next/include/trace/events/fs_dax.h`
- Purpose: DAX filesystem tracepoints for PMD/PTE faults, zero-hole handling, and DAX writeback ranges.
- Important symbols/config: event classes `dax_pmd_fault_class`, `dax_pmd_load_hole_class`, `dax_pte_fault_class`, `dax_writeback_range_class`; concrete events distinguish enter/done and fallback cases.
- Dependencies/integration: uses `inode`, `vm_fault`, `folio`, `VM_SHARED`, `FAULT_FLAG_TRACE`, and `VM_FAULT_RESULT_TRACE`. It exposes DAX fault-resolution behavior at page-table granularity.
- Risks/study notes: printed addresses and `pgoff` values are key for correlating mmap faults with persistent-memory layout; PMD vs PTE traces imply hugepage fallback behavior. Study the paired enter/done events and the explicit hole/fallback cases to understand DAX miss handling.

## `sources/bpf-next/include/trace/events/fscache.h`
- Purpose: FS-Cache tracing for object lifetime, refcounts, active/access counts, acquire/relinquish/invalidate/resize flows, with compact symbolic state codes.
- Important symbols/config: local enums `fscache_*_trace` plus macro tables `fscache_cache_traces`, `fscache_volume_traces`, `fscache_cookie_traces`, `fscache_active_traces`, `fscache_access_traces`; events mostly log debug IDs and ref/access counters rather than pointers.
- Dependencies/integration: depends on `struct fscache_cookie` and volume/cache internals exposed via `linux/fscache.h`; integrates with FS-Cache internal refcounting and workqueue/state-machine paths.
- Risks/study notes: symbolic tables are the main readability layer and must stay synchronized with enum additions; output is intentionally terse, so understanding requires mapping IDs across events. Study cookie/volume/cache lifetimes separately, then access vs active count semantics.

## `sources/bpf-next/include/trace/events/fsi.h`
- Purpose: generic FSI bus tracepoints for master reads/writes/results, break/scan/unregister, slave discovery, and device enumeration.
- Important symbols/config: events record `master->idx`, link/id/address/size tuples, copied data payloads up to 4 bytes, scan state, CFAM IDs, device engine type/unit/version.
- Dependencies/integration: depends on FSI core structures (`fsi_master`, `fsi_slave`, `fsi_device`) and their topology metadata. This is the common observability layer above transport-specific masters.
- Risks/study notes: write/read result events memcpy raw transfer data into fixed `__u32` storage, so trace assumes small accesses; topology events are useful for discovery-state debugging rather than data-plane timing. Study this file before the transport-specific FSI master headers.

## `sources/bpf-next/include/trace/events/fsi_master_aspeed.h`
- Purpose: Aspeed FSI master tracepoints focused on OPB bus accesses, error registers, and CFAM reset start/end.
- Important symbols/config: `fsi_master_aspeed_opb_read`, `_write`, `_error`, `_cfam_reset`; fields expose OPB address/value/size plus controller status and IRQ status registers.
- Dependencies/integration: transport-specific to the Aspeed FSI master implementation; complements generic `fsi.h` by exposing underlying OPB bridge behavior.
- Risks/study notes: useful only with knowledge of Aspeed status/IRQ bit meanings, which are not defined here; trace output is register-centric. Study alongside the driver’s error-handling path.

## `sources/bpf-next/include/trace/events/fsi_master_ast_cf.h`
- Purpose: AST CF coprocessor-backed FSI master tracepoints for command submission, responses, CRC retry paths, busy polling, and address command selection.
- Important symbols/config: events include `fsi_master_acf_send_request`, `_copro_response`, `_crc_rsp_error`, `_poll_response_busy`, and ABS/REL/SAME address command traces; message framing uses `struct fsi_msg`.
- Dependencies/integration: tied to `struct fsi_master_acf` and its coprocessor protocol. It reveals low-level command encoding (`msg/bits/rbits`) and response CRC handling.
- Risks/study notes: print strings include protocol-framed values rather than abstracted transactions; one response trace ends with `\n` in format, which differs from most tracepoints. Study retry/busy events to understand error recovery on this transport.

## `sources/bpf-next/include/trace/events/fsi_master_gpio.h`
- Purpose: bit-banged GPIO FSI master tracepoints for raw inbound/outbound bitstreams, clocking zeros, breaks, CRC retries, busy polling, and address command modes.
- Important symbols/config: `fsi_master_gpio_in/out` mask payloads to active bit width; auxiliary events mirror the AST CF transport’s ABS/REL/SAME address and retry semantics.
- Dependencies/integration: tied to `struct fsi_master_gpio`; serves as a very low-level waveform/logical-bit observability layer for the GPIO transport.
- Risks/study notes: `msg & ((1ull<<bits)-1)` is undefined if `bits == 64`, so callers likely constrain bit counts; traces are transport-level and need protocol knowledge to decode. Study together with generic FSI traces to map bitstream activity to logical operations.

## `sources/bpf-next/include/trace/events/fsi_master_i2cr.h`
- Purpose: I2C-responder FSI master tracepoints for command transport, read/write payloads, status words, and status-error reporting.
- Important symbols/config: events `i2cr_i2c_error`, `i2cr_read`, `i2cr_status`, `i2cr_status_error`, `i2cr_write`; they snapshot command/data byte arrays and identify the I2C bus/address.
- Dependencies/integration: depends on `struct i2c_client`; this is another transport-specific backend for FSI over an I2C-attached responder.
- Risks/study notes: output is raw-byte oriented and endianness-sensitive because command/data are copied as byte arrays; no symbolic decoding of status/error fields is provided here. Study with the transport protocol documentation rather than generic FSI semantics alone.

## `sources/bpf-next/include/trace/events/fsverity.h`
- Purpose: tracepoints for fs-verity enablement and runtime Merkle-tree verification activity.
- Important symbols/config: `fsverity_enable`, `fsverity_tree_done`, `fsverity_verify_data_block`, `fsverity_merkle_hit`, `fsverity_verify_merkle_block`; `fsverity_tree_done` emits dynamic arrays for root hash and file digest.
- Dependencies/integration: depends on fs-verity internal structs `merkle_tree_params` and `fsverity_info`; integrates with file-size and Merkle-tree construction/verification flow.
- Risks/study notes: trace surface exposes cryptographic material sizes and digests directly, so tooling may rely on exact hex formatting; good for separating build-time tree generation from read-time verification hits. Study enable/build versus verification-hit paths independently.

## `sources/bpf-next/include/trace/events/gpio.h`
- Purpose: minimal generic GPIO tracepoints for direction changes and value get/set operations.
- Important symbols/config: only `gpio_direction` and `gpio_value`; fields are small and human-readable (`gpio`, direction/get-set flag, result/value).
- Dependencies/integration: generic tracepoint-only dependency on GPIO core call sites; no device-name or controller context is included.
- Risks/study notes: intentionally sparse, so correlation across controllers depends on GPIO numbering stability; suitable for lightweight debugging but not topology reconstruction.

## `sources/bpf-next/include/trace/events/gpu_mem.h`
- Purpose: single tracepoint for reporting total GPU-addressable memory usage changes globally or per process.
- Important symbols/config: `gpu_mem_total(gpu_id, pid, size)` where `pid == 0` denotes global totals and positive `pid` denotes per-process totals.
- Dependencies/integration: generic instrumentation contract for GPU drivers; no driver-private structs are referenced, making it a cross-driver tracing ABI.
- Risks/study notes: semantics depend on drivers emitting events consistently on alloc/free/import/unimport paths; it reports totals, not deltas or allocation identities, so sampling interpretation matters.

## `sources/bpf-next/include/trace/events/habanalabs.h`
- Purpose: HabanaLabs accelerator tracepoints for MMU map/unmap, DMA alloc/free, DMA map/unmap, firmware/protocol command flow, and register/ELBI accesses.
- Important symbols/config: reusable templates `habanalabs_mmu_template`, `*_dma_alloc_template`, `*_dma_map_template`, `*_comms_template`, `*_reg_access_template`; device identity is captured via `dev_name(dev)`.
- Dependencies/integration: tied to Habana driver internals but uses generic `struct device` and DMA direction types; useful for correlating host-visible memory management with device command traffic.
- Risks/study notes: callers pass `const char *caller`/`op_str` pointers directly into trace entries, so their string lifetime must be static or otherwise safe; size fields are printed as 32-bit hex even when sourced from `size_t`. Study memory-management traces separately from command/register traces.

## `sources/bpf-next/include/trace/events/handshake.h`
- Purpose: tracepoints for kernel handshake offload/request lifecycle and TLS record/alert visibility.
- Important symbols/config: enum export helpers for TLS record content types and alert levels/descriptions; event classes for request lifecycle, fd-based netlink commands, errors, and alert emission/reception; `tls_contenttype`, `tls_alert_send`, `tls_alert_recv` print socket endpoint addresses.
- Dependencies/integration: depends on handshake request objects, sockets, TLS protocol constants, and `net_probe_common.h` address-storage helpers. It spans both handshake request management and TLS record observation.
- Risks/study notes: network-namespace inode is recorded but not printed in most formats; address capture assumes inet/TLS socket context; symbolic TLS enums are part of user-facing trace readability and must track protocol constant additions. Study request lifecycle traces first, then netlink control events, then TLS content/alert observability.

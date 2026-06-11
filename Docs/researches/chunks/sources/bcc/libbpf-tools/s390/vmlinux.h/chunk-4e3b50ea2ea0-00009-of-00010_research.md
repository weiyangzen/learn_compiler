## `sources/bcc/libbpf-tools/s390/vmlinux.h`

Purpose: this chunk is a generated kernel type/header dump, not handwritten algorithmic code. It exposes large portions of the Linux kernel ABI and data-model needed by consumers that include `vmlinux.h`, especially layout-sensitive code. The visible region is dominated by tracepoint payload structs, kernel subsystem object layouts, and XFS on-disk/in-memory metadata.

Important symbols/configuration:
- `trace_event_raw_xfs_*` structs define tracepoint payload layouts for many XFS events: allocation, btree ops, attrs, reflink/exchange, logging, quota, iomap, inode lifecycle, shutdown, fsmap, etc. These are layout contracts for tracing, not behavior.
- Generic tracing infrastructure appears via `tracepoint`, `trace_probe_event`, `trace_kprobe`, `trace_uprobe`, `tracer`, `tracer_flags`, `trace_array`-adjacent helper structs, `tracing_map*`, and many `btf_trace_*` / `btf_bpf_*` function typedefs. This indicates the file is intended to support BPF/tracing-facing type access across raw tracepoints, kprobes/uprobes, and BTF helpers.
- A very large XFS surface is present:
  - On-disk metadata/layout structs: `xfs_dsb`, `xfs_sb`, `xfs_agf`, `xfs_agi`, `xfs_agfl`, `xfs_dinode`, `xfs_dir*`, `xfs_attr*`, `xfs_disk_dquot`, `xlog_rec_header`.
  - In-memory runtime state: `xfs_mount`, `xfs_inode`, `xfs_trans`, `xfs_log_item`, `xlog`, `xfs_cil`, `xfs_perag`, `xfs_group`, `xfs_buf`, `xfs_btree_cur`, `xfs_da_args`, `xfs_defer_pending`, `xfs_dquot`, `xfs_rtgroup`.
  - Intent/done log items for deferred ops: `xfs_bui/bud`, `xfs_cui/cud`, `xfs_rui/rud`, `xfs_xmi/xmd`, `xfs_attri/attrd`, `xfs_efi/efd`.
- Other subsystem ABI blocks are also visible and may matter to tools reusing this header: `virtio_*`, `vring_*`, `udp_*`, `unix_sock`, `tty_*`, `vm_area_struct`, `userfaultfd_*`, `xdp_*`, `xsk_*`, `xfrm_*`, `zpci_*`, compression structs (`xz_*`, `zstd_*`, `zram_*`, `zswap_*`).

Dependencies and integration role:
- This file depends on exact kernel type definitions and configuration-selected fields/enums from the target s390 kernel build. Many structs reference other kernel types only by declaration (`struct xfs_mount`, `struct xfs_trans`, `struct bpf_map`, etc.), so inclusion order and matching companion definitions matter.
- Layout-sensitive details are explicit: `__be*`/`__le*` endianness annotations, packed structs, bitfields, zero-length/flexible arrays, and arch-specific padding holes. Those are critical for binary compatibility.
- XFS tracing structs integrate tracepoint data with the XFS runtime structs declared later in the chunk; the same header therefore supports both event decoding and direct field access into live kernel objects.
- The BTF helper typedef block ties these types to verifier-visible helper signatures; consumers can use the same header for helper prototypes plus object layouts.

Risks:
- This is highly brittle across kernel versions/configs. Field order, presence, and padding can change; any consumer that hardcodes offsets or assumes a field exists everywhere risks silent breakage.
- Endianness and packing are significant. XFS on-disk structs such as `xfs_dsb`, `xfs_agf`, `xfs_dinode`, `xlog_rec_header` mix `__be*`/`__le*`; reading them as host-endian scalars without conversion is incorrect.
- The chunk contains both on-disk and in-memory representations with similar names (`xfs_dsb` vs `xfs_sb`, `xfs_dinode` vs `xfs_log_dinode`, `xfs_attr3_*` vs in-core `xfs_attr3_i*` forms). Confusing those would produce wrong decoding or tracing output.
- Many arrays are zero-length/flexible tails (`char __data[0]`, `...[0]` records, variable-length log formats). Size is contextual and cannot be inferred from `sizeof` alone.

Study notes:
- Treat this file as ABI/schema data. There is no control flow here; the research value is in understanding layout families and naming conventions.
- For XFS, the visible hierarchy is:
  - filesystem-wide state: `xfs_mount`, `xlog`, `xfs_cil`
  - allocation-group / realtime-group state: `xfs_group`, `xfs_perag`, `xfs_rtgroup`
  - per-object state: `xfs_inode`, `xfs_buf`, `xfs_dquot`
  - tree/navigation machinery: `xfs_btree_cur`, `xfs_btree_ops`, `xfs_da_state`, `xfs_iext_*`
  - deferred-intent logging: the various `*_log_format` and `*_log_item` pairs.
- For tracing-oriented work, start from `trace_event_raw_xfs_*` names matching kernel tracepoints, then map payload fields back to the corresponding XFS runtime structs declared later in the same chunk.
- Because this is only a partial chunk, conclusions should stay at the schema/layout level; behavior, lifetimes, and call paths are not visible here.

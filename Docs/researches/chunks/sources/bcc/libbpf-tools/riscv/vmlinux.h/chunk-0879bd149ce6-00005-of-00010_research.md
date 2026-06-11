## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

This chunk is a large mid-file slice of `vmlinux.h` that mirrors kernel type layouts rather than implementing behavior. In practice, its purpose is to provide compile-time C definitions for kernel structs, enums, bitfields, flexible-array shapes, and callback signatures so BPF/libbpf code can name kernel objects and read fields with correct RISC-V layout assumptions.

Important visible symbol clusters:
- Firmware / platform / bus types: `efi_*`, `ehci_*`, `hc_driver`, `platform_device`, `fwnode_*`, `generic_pm_domain`, `regulator_*`, `gpio_*`, `i2c_*`, `hid_*`, `fb_*`, `hwmon_*`, `iio_*`.
- Filesystem and VFS-heavy layouts: `export_operations`, `file_operations`, `inode_operations`, `fs_context`, `fs_parameter_spec`, many `ext4_*` structs, FAT structs, `fiemap*`, `fsmap*`, `fsnotify_*`.
- Networking ABI/state: `ethtool_*`, `ethnl_*`, `flow_*`, `fib*`, `inet*`, `icmp*`, `igmp*`, `ipv6_*`, `genl_*`, `gss_*`.
- Async/I/O internals: `epoll*`, `event*`, and a large `io_uring` block (`io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, `io_rings`, resource tables, timeout/poll/buffer structs).
- ELF / core-dump layouts: `Elf32_*`, `Elf64_*`, `elf_prstatus`, `elf_note_info`, `memelfnote`.

Dependencies are pervasive and structural. Most definitions rely on earlier kernel typedefs and primitives such as `u32`, `__le32`, `__be32`, `list_head`, `hlist_node`, `rb_node`, `xarray`, `spinlock_t`, `mutex`, `atomic_t`, `refcount_t`, `work_struct`, `timer_list`, `delayed_work`, `callback_head`, `wait_queue_head_t`, and forward-declared subsystem structs (`net_device`, `task_struct`, `super_block`, `inode`, `file`, `usb_hcd`, `bio`, `sock`, etc.). The header’s integration role is therefore as an ABI/type bridge: BPF-side code includes these definitions to access kernel memory with the same field order, padding, bitfield packing, and flexible-array conventions the running kernel uses.

High-value study areas in this slice:
- `ethtool_ops`, `ethnl_request_ops`, and `flow_*` show how NIC feature control, RSS, flow classification, and offload metadata are represented.
- `ext4_sb_info`, `ext4_inode_info`, and related `ext4_fc_*`/extent structs expose ext4 runtime state, allocation, fast-commit, and extent-tree formats.
- `io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, and ring offset structs capture the core io_uring in-kernel model: SQ/CQ layout, registered resources, async work, timeouts, poll, and task-work completion.
- `fib*` / `inet*` / `ipv6_*` groups reveal routing table, nexthop, bind bucket, socket, and protocol handler layouts that are common BPF tracing targets.

Risks and caveats:
- This is layout-sensitive kernel ABI data, not a stable API. Any kernel version or config drift can reorder fields, change bitfields, or resize flexible-array tails.
- Many structs use zero-length/flexible arrays (`[0]`) and packed/bitfield forms (`__attribute__((packed))`, sub-byte flags). BPF code must not assume normal C object sizing beyond the fixed prefix.
- Several structs embed function pointers and callback tables (`*_ops`, protocol handlers). These are useful for identification but unsafe to treat as callable interfaces from BPF.
- Duplicate or near-duplicate kernel/user/compat forms appear (`elf_note_info` vs `elf_note_info___2`, `fb_fix_screeninfo` vs `fb_fix_screeninfo32`, `ff_effect` vs compat variant). Tooling must match the exact struct used by the traced path.
- Because this is only chunk 5/10, no conclusions should be made about header prologue, macros, enums, or related helper typedefs not visible here.

Study notes:
- Read this file as a schema dump. The main value is field names, nesting, and layout boundaries.
- When researching a subsystem, start from its top-level state carrier in this chunk: `io_ring_ctx`, `ext4_sb_info`, `fib6_info`, `ethtool_ops`, `hid_device`, `iio_dev`, `generic_pm_domain`.
- Pay attention to embedded lists/RCU/work/timer fields; they indicate object lifetime and concurrency patterns even without function bodies.
- For BPF use, prefer stable observational fields over internal counters/flags unless the target kernel version is tightly controlled.

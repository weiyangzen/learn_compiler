## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a generated kernel type snapshot, not handwritten logic. Its purpose is to expose LoongArch Linux 6.14 struct/union/enum layouts to `bcc/libbpf-tools`, so BPF programs and companion user space can compile against kernel-visible types without pulling full kernel headers at build time.

Important symbols in this slice are mostly ABI/layout carriers grouped by subsystem:
- Networking and ethtool: `ethtool_*`, `flow_dissector_*`, `flow_rule`, `flow_action*`, `fib*`, `flowi*`, `icmp*`, `igmp*`, `inet*`, `ipv6_*`, `igb_*`.
- Filesystems and VFS: `export_operations`, `ext2_*`, `ext4_*`, `file*`, `fs_context*`, `fs_parameter*`, `fscrypt_*`, `fsverity_*`, `fanotify_*`, `fsnotify_*`, `fiemap*`.
- Input/display/device plumbing: `input_*`, `evdev*`, `fb_*`, `gpio_*`, `hid_*`, `hda_*`, `i2c_*`.
- RDMA and other kernel subsystems: `ib_*`, `futex*`, `fscache*`, `fwnode_*`, `genl_*`, `hrtimer*`.

Dependencies are entirely on other kernel types visible by name in the same generated universe: primitive fixed-width types, endian-tagged integers, flexible-array structs, forward declarations, and core kernel container types like `list_head`, `rb_root`, `work_struct`, `mutex`, `spinlock_t`, `net_device`, `inode`, `super_block`, `file`, and `sk_buff`. This header is therefore tightly coupled to exact kernel BTF/type layouts rather than stable source APIs.

Integration role: this file acts as the architecture/version-specific type contract for libbpf tooling. The presence of storage (`ext4_sb_info`, `ext4_inode_info`), network routing (`fib6_info`, `fib_info`), device driver (`igb_adapter`, `hid_device`, `hda_codec`), and VFS (`file_operations`, `file_system_type`) structs indicates it supports probes that need to read deep kernel state across many subsystems. Nothing here implements behavior; it enables safe field access from tracing code.

Risks:
- Layout drift is the main risk. These definitions are kernel-version and architecture specific; using them against a mismatched runtime kernel can break field reads.
- Many structs use bitfields, flexible arrays, anonymous unions, and embedded synchronization primitives, all of which are fragile for manual offset assumptions.
- This chunk is partial and ends mid-definition (`inet_connection_sock_af_ops`), so it is not safe to assume completeness from this excerpt alone.
- Generated headers can expose internal-only structs (`ext4_sb_info`, `ib_device_ops`, `igb_ring`) whose fields are especially unstable across releases.

Study notes:
- Treat this as BTF-derived schema. The highest-value review path is to identify which exact structs the corresponding BPF programs dereference, then study only those fields.
- Prefer CO-RE-style field relocation logic over hard-coded offsets; this header exists to supply names and layouts, not stability.
- The densest ABI-relevant areas in this chunk are the networking path (`flow_*`, `fib*`, `inet*`), filesystem internals (`ext2_*`, `ext4_*`, `fscrypt_*`), and driver state blocks (`igb_*`, `hid_*`, `hda_*`, `ib_*`).
- Because this is generated, anomalies like repeated patterns, zero-length arrays, and broad subsystem coverage are expected and should not be interpreted as design cohesion.

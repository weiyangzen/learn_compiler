## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

**Purpose**
This chunk is a generated kernel type layout header, not handwritten logic. It exposes LoongArch kernel struct/union/typedef definitions so libbpf/BPF code can compile against concrete kernel data layouts. The visible slice is especially heavy on networking, filesystems, device/input subsystems, HID/I2C, and RDMA/Infiniband objects.

**Important symbols and configuration**
Key families visible here:
- `ethtool_*`, `flow_dissector_*`, `flow_rule`, `flow_action_*`: NIC feature control, RSS/RXNFC, classifier/offload, packet key extraction.
- `fib_*`, `fib6_*`, `flowi*`, `if*`, `icmp*`, `igmp*`, `inet*`: IPv4/IPv6 routing, rules, nexthops, socket corking/bind state, multicast and ICMP protocol metadata.
- `ext2_*`, `ext4_*`, `fscrypt_*`, `fsverity_*`, `fs_context*`, `file_*`: on-disk filesystem formats plus in-memory VFS/ext{2,4} state, encryption and verity metadata.
- `fanotify_*`, `fsnotify_*`, `event_*`, `trace_*`, `ftrace_*`: fs notification, tracing, event trigger, and ring-buffer-facing structs.
- `fb_*`, `gpio_*`, `hid_*`, `i2c_*`, `hda_*`, `hwmon_*`: user/kernel ABI and driver-facing device model structs for framebuffer, GPIO, HID, I2C, HDA audio, hwmon.
- `ib_*`, `rdma_*`: the RDMA/Infiniband core object model, especially `ib_device_ops`, `ib_qp`, `ib_cq`, `ib_mr`, `ib_pd`, `ib_port_attr`.
- Core memory/layout-sensitive primitives show up throughout: `folio`, `page`, `callback_head`, `list_head`, `rb_root`, `xarray`, `work_struct`, `timer_list`.

Notable layout patterns:
- Extensive use of flexible arrays / zero-length tails: `data[0]`, `entries[0]`, `rule_locs[0]`, etc.
- Bitfields and packed wire/on-disk structs: e.g. `flow_dissector_mpls_lse`, `icmpv6_nd_ra`, `fileIdentDesc`, `hid_descriptor`.
- Endianness-annotated scalars: `__le*`, `__be*`, which matter for raw field interpretation in tracing tools.

**Dependencies**
This chunk depends on many kernel-wide types that are only referenced here by name or forward declaration, such as `struct net_device`, `struct inode`, `struct super_block`, `struct sk_buff`, `struct bio`, `struct pci_dev`, `struct input_dev`, `struct phy_device`, `struct ib_uobject`, plus enums and typedefs defined elsewhere in the same generated header. It also relies on kernel synchronization/container primitives and architecture-sized integer typedefs.

**Integration role**
Within `libbpf-tools`, this header serves as the BTF-derived schema for CO-RE style field access. Tools do not call functions here; they depend on exact field names, offsets, nesting, and signedness when reading kernel memory from BPF programs. The breadth of visible structs suggests this header supports tracing across NICs, routing, storage/filesystems, device drivers, and RDMA with one architecture-specific type database.

**Risks**
- High ABI sensitivity: field order, padding, bitfields, and flexible-array placement must match the target kernel exactly.
- Arch specificity: this is LoongArch-specific generated output; reusing assumptions on another architecture is unsafe.
- Version drift: structs like `ext4_sb_info`, `ib_device_ops`, `fib6_info`, `hid_device`, and `igb_adapter` are large and historically change across kernel releases.
- Partial-view hazard: many referenced enums, constants, and companion structs are outside this chunk, so semantic interpretation is incomplete even when layout is visible.
- BPF study risk: on-disk structs (`ext4_super_block`, `ext2_inode`, UDF descriptors) and in-memory structs (`ext4_inode_info`, `inet_connection_sock`, `ib_device`) coexist here; confusing them would lead to wrong tracing assumptions.

**Study notes**
- Treat this file as a layout catalog, not an implementation file.
- For BPF work, focus on stable anchor structs in your target path, then trace only the fields you actually need through nested members.
- Be cautious with:
  - bitfields,
  - packed protocol/on-disk records,
  - flexible-array tails,
  - unions that alias multiple protocol or subsystem views.
- The large subsystem clusters worth separate follow-up study from this chunk are:
  - network flow classification/offload,
  - ext4 + fscrypt/fsverity internals,
  - RDMA object lifecycle via `ib_device_ops`,
  - driver-facing device structs like `igb_adapter`, `hid_device`, and `gpio_chip`.

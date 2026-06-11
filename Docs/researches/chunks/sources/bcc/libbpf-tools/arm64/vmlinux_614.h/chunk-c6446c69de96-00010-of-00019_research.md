## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

This chunk is part of a generated `vmlinux.h`-style kernel type snapshot for arm64 Linux 6.14, not handwritten driver logic. Its purpose is to expose kernel BTF-derived type/layout information to libbpf/BPF programs and related tooling so they can compile against concrete kernel struct shapes. The content here is almost entirely struct/union/typedef declarations, with many forward declarations and function-pointer vtables.

Important visible symbol groups:
- DesignWare / Synopsys device families: `dw_pcie*`, `dw_wdt*`, `dwapb_gpio*`, `dwc2_*`, `dwc3_*`, `dwcmshc_*`. These encode host/device controller state, register save areas, DMA descriptors, endpoint/channel state, quirk flags, and ops tables.
- Intel networking families: multiple generations of `e1000_*`/`e1000_hw___N`/`e1000_mac_info___N`/ring/descriptor structs. The `___2` / `___3` / `___4` suffixes are generator-renamed collisions, so consumers must use the exact emitted type names.
- Filesystem internals: ext4 directory/index/extent/journal/allocation state (`dx_*`, `ext4_*`), FAT metadata (`fat_*`), export/file-lock/fiemap structs, and ELF core-dump note types.
- Core kernel/runtime plumbing: `eventpoll`/`epitem`, `eventfd_ctx`, `file_operations`, `file_system_type`, `files_struct`, `fb_*`, `efi_*`, `extcon_*`, `fanotify_*`, `flow_*`, `fib_*`.
- Networking/offload/device blocks: `enetc_*`, `fec_*`, `fman_*`, `ethtool_*`, `flow_rule`, `flow_action`, route/NH tables.

Dependencies and integration role:
- This header depends on the wider kernel type universe through forward declarations like `struct device`, `struct net_device`, `struct inode`, `struct work_struct`, `struct pci_dev`, `struct usb_gadget`, etc. The chunk shows declaration-level coupling, not implementation.
- The main integration role is ABI/layout matching for BPF CO-RE and other binary-introspection code. Flexible arrays (`foo[0]`), packed protocol structs, nested unions, and bitfields let tools read kernel memory or decode in-kernel objects with correct offsets.
- Several declarations are UAPI/protocol-facing (`ethtool_*`, `efi_*`, `fb_*`, `fanotify_*`, `flock*`, `file_handle`, `fiemap*`), while many others are pure internal kernel driver state and not stable APIs.

Configuration/layout details worth noting:
- Heavy use of function-pointer ops tables (`dw_pcie_ops`, `watchdog_ops`, `ethtool_ops`, `ffa_ops`, `export_operations`, `file_operations`) means behavior is dispatched indirectly; BPF consumers usually care about the containing object layout, not the callable functions.
- Many structs are version- and config-sensitive: large quirk bitfields in `struct dwc3`, controller save-state structs in `dwc2_*`, and enormous `ext4_sb_info`/`ext4_inode_info` show how much private state can shift across kernel releases.
- Packed/on-wire or firmware-facing layouts appear throughout: EC request/response structs, EFI protocol tables, descriptor rings (`e1000_*desc`, `enetc_*_bd`, `ehci_*`, `dwc3_trb`), and filesystem on-disk structs (`ext4_super_block`, `fat_boot_sector`, `elf*`).

Risks for users of this header:
- Kernel-version coupling is the main risk. This file is specifically `vmlinux_614.h`; field offsets, bitfields, and even type existence can change on a different kernel or config.
- Internal structs here are not stable contracts. Using deep driver-private fields from BPF programs is fragile unless guarded by CO-RE relocations and minimal field usage.
- Generator-renamed types (`___2`, `___3`, etc.), flexible arrays, anonymous unions/bitfields, and `__attribute__((packed))` raise parsing and portability hazards for external codegen or manual offset assumptions.
- Some visible structs mix UAPI-looking names with internal-only context; consumers should distinguish “safe to decode from syscalls/ioctls” from “kernel-private runtime state.”

Study notes:
- Treat this file as a type dictionary. Start from the subsystem you care about and map only the fields you need.
- For storage/filesystem work, the high-value types in this chunk are `ext4_*`, `dx_*`, `fat_*`, `fiemap*`, and `file_*`.
- For device/USB/networking work, the highest-signal clusters are `dwc2_*`, `dwc3_*`, `e1000_*`, `enetc_*`, `fec_*`, `fman_*`, and `ethtool_*`.
- When reading BPF programs against this header, pay attention to whether they access stable UAPI-ish structs or volatile driver internals; that usually predicts maintenance cost.

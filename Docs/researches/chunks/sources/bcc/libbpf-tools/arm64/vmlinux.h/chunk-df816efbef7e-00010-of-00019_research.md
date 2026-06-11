## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

This chunk is a generated Linux kernel type snapshot, not handwritten logic. Its purpose is ABI/layout exposure: it gives BPF/libbpf tooling concrete C struct, union, enum-backed field layouts for the target ARM64 kernel so probes can read kernel memory safely by symbol/type name instead of re-declaring ad hoc layouts.

Important visible symbol clusters:
- Synopsys/DesignWare platform drivers: `dw_pcie`, `dw_pcie_ops`, `dw_pcie_ep_ops`, `dw_wdt`, `dwapb_gpio`, `dwc2_*`, `dwc3_*`, `dwcmshc_*`. These are mostly device state structs plus ops tables, register backups, DMA descriptors, endpoint/channel state, and platform glue.
- Intel NIC families: multiple generations of `e1000_*` structs (`e1000_hw`, `e1000_adapter`, `e1000_ring`, descriptor unions, per-generation `*_ops` tables). The suffixed variants like `e1000_hw___2/___3/___4` show namespace collision handling in generated output.
- Storage/filesystem ABI: ext4 on-disk and in-memory state (`ext4_super_block`, `ext4_inode`, `ext4_group_desc`, `ext4_extent*`, `ext4_sb_info`, fast-commit structs), FAT on-disk headers, ELF note/header structs, EFI tables/protocols.
- Networking control plane/user ABI: `ethtool_*`, `flow_*`, `fib_*`, `fanotify_*`, `eventpoll`/`epoll`, `file_operations`, `file_system_type`.
- SoC/vendor driver state: Exynos, ENETC, FMan, FEC, EHCI, extcon, EDAC, FFA, etc., again mostly opaque state + callback tables + hardware descriptor layouts.

Dependencies and integration role:
- Almost every struct depends on core kernel primitives visible only by reference here: `struct device`, `net_device`, `platform_device`, `pci_dev`, `list_head`, `spinlock_t`, `mutex`, `work_struct`, `timer_list`, `dma_addr_t`, `resource_size_t`, and many subsystem enums.
- Function-pointer tables such as `dw_pcie_ops`, `ethtool_ops`, `export_operations`, `evtchn_ops`, `fman_*` callbacks encode subsystem polymorphism; BPF readers usually care about the containing object layout, not calling these callbacks.
- Descriptor/ring structs (`dwc3_trb`, `e1000_*_desc`, `enetc_*_bd`, `ehci_qtd/qh/itd`) are the most ABI-sensitive pieces for tracing DMA submission/completion paths.
- On-disk/on-wire structs (`ext4_*`, `fat_*`, `efi_*`, `ethtool_*`, `fanotify_*`) matter when probes correlate kernel memory with persistent formats or UAPI payloads.

Risks and caveats:
- This file is kernel-version-specific. Field offsets, bitfields, flexible-array tails, and even duplicated renamed types can change across builds; any consumer must rely on CO-RE/BTF semantics rather than hardcoded offsets.
- Packed and zero-length/flexible-array patterns (`msg[0]`, `entries[0]`, `data[0]`) are common here and easy to misuse in manual code.
- Bitfields and endianness-sensitive descriptors (`__le16/__le32/__be32`, packed protocol structs, MMIO/register mirrors) make blind casting risky.
- In-memory structs like `ext4_sb_info`, `dwc2_hsotg`, `dwc3`, `e1000_adapter`, `enetc_ndev_priv` are large, stateful, and pointer-rich; reading them from BPF usually requires narrow, offset-stable field selection.
- Generated name mangling (`___2`, `___3`) signals multiple original kernel types with conflicting names; researchers should map by field content, not suffix intuition.

Study notes:
- Treat this chunk as a type atlas. Group it mentally into driver state, ops tables, DMA/ring descriptors, filesystem/on-disk metadata, and syscall/UAPI structs.
- For tracing-oriented work, prioritize queue/ring state (`next_to_use`, `next_to_clean`, DMA addresses, status fields), device role/mode fields, and stats counters.
- For filesystem work, separate on-disk ext4/FAT structs from runtime ext4 state; both are present and serve very different purposes.
- For NIC/USB drivers, the callback tables tell you which subsystems are extensible, while the descriptor structs tell you what is actually transferred to hardware.
- Because this is only a partial chunk, conclusions should stay at layout/ABI level; there is no executable logic here to confirm control flow.

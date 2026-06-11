## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

This chunk is a generated Linux kernel type-layout header, not handwritten program logic. Its purpose is to expose kernel data structure shapes for arm64 6.14-era BPF/libbpf tooling, so consumers can compile against concrete struct layouts and field names. The visible slice spans many subsystems and mostly consists of `struct` declarations, function-pointer vtables, packed wire/ABI records, and driver-private state.

Important symbols in this chunk are subsystem-defining layouts rather than algorithms:
- NFS/NLM: `nfs_rpc_ops`, `nfs_server`, `nfs_renamedata`, `nfs_unlinkdata`, `nlm_*`, `pnfs_*` describe RPC operation tables, server/session state, lock-manager state, and pNFS layout plumbing.
- Networking/control plane: `nh_*` nexthop/netlink structs, `packet_sock`/`packet_ring_buffer`, `page_pool`, `phy_*`, `phylink*`, `proto`, `proto_ops`, `raw_sock`, `ping*`.
- Core kernel observability/ABI: `perf_event_attr`, `perf_event`, `perf_buffer`, `perf_event_mmap_page`, `proc_*`, `pid*`, `poll*`, `printk_*`, `ptp_*`, `power_supply*`.
- Bus/device core and endpoint frameworks: `pci_bus`, `pci_dev`, `pci_driver`, `pci_host_bridge`, `pci_epc*`, `pci_epf*`, `platform_device_info`, `platform_driver`, `pnp_*`, `pinctrl*`, `pinmux*`, `pwm_*`.
- Secure/firmware/vendor blocks: `optee*`, `qcom_*`, `rcar_*`, `ravb_*`, `owl_*`, `orion_*`, `npcm_*`, `nxp_fspi*`, many of them carrying MMIO bases, IRQs, clocks, DMA channels, reset controls, and function tables.

Dependencies are entirely on kernel-internal type graphs. Nearly every struct references other kernel types such as `device`, `inode`, `net_device`, `rpc_task`, `work_struct`, `list_head`, `spinlock_t`, `mutex`, `completion`, `irq_domain`, `regmap`, and subsystem-specific enums. This means the header is tightly coupled to exact kernel configuration, architecture, packing, and forward declarations; it is not a stable standalone API.

Integration role: in a libbpf-tools tree, a file like this typically acts as a compile-time schema for CO-RE/BTF-aware tooling. BPF programs and supporting code can name kernel structs and fields without carrying full kernel sources. The chunk’s many packed/on-wire records (`__attribute__((packed))`, bitfields, zero-length/flexible arrays, protocol structs like `ptp_header`, `pppoe_hdr`, `optee_msg_arg`) are especially ABI-relevant.

Risks:
- Layout drift: these structs are kernel-version-specific; even small field reorderings or config-dependent members can break assumptions.
- Bitfield/packing sensitivity: many definitions use bitfields, packed structs, and flexible arrays, which are fragile across compilers/architectures if consumed incorrectly.
- Partial-view hazard: this chunk contains only declarations, so semantic behavior of function pointers and state machines is not visible here.
- Overbreadth: the file aggregates unrelated subsystems; readers should avoid assuming cross-subsystem coupling beyond shared kernel primitives.

Study notes:
- Treat this as a reference map of kernel memory layouts, not as executable logic.
- For research, group by subsystem prefix (`nfs_`, `pci_`, `phy_`, `perf_`, `qcom_`, `rcar_`) rather than reading linearly.
- Pay extra attention to vtables (`*_ops`), packed protocol structs, and driver private structs with MMIO/IRQ/clock fields, since those are the most integration- and ABI-significant elements in this slice.

## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

This chunk is part of an auto-generated `vmlinux.h` for `arm64`: a flattened kernel type/ABI snapshot, not normal handwritten implementation. It exposes struct/union/typedef layouts that libbpf-based BPF programs can compile against and access via CO-RE/BTF relocations. There is no executable logic here; the value is in field names, nesting, packing, and type presence.

Purpose and integration role:
- Serves as the kernel data-model bridge for BPF tooling in `bcc/libbpf-tools`.
- Encodes subsystem-visible layouts for networking, storage, MM, filesystems, devices, IPC, virtualization, and RDMA.
- Lets probes read kernel memory safely by symbolic field access instead of hard-coded offsets, assuming matching BTF at build/runtime.

Important visible symbol groups:
- Core MM/filesystem types: `page`, `folio`, `folio_walk`, `free_area`, `fs_context`, `fs_parameter`, `fs_struct`, `fsnotify_group`, `fscache_*`, `hugetlb*`.
- Networking/protocol/kernel infra: `ftrace_*`, `genl_*`, `geneve_opt`, `gnet_*`, `gpio_*`, `gre_*`, `icmp*`, `igmp*`, `if*`.
- Freescale/NXP device families: `fman_*`, `fsl_dspi*`, `fsl_edma*`, `fsl_ifc*`, `fsl_lpspi*`, `fsl_mc*`, `fsl_qspi*`.
- Qualcomm/SoC IPC and buses: `rpmsg_endpoint`, `glink_*`, `geni_*`, `icc_*`.
- Hisilicon families: `hisi_sas*`, `hisi_pmu*`, `hisi_*clk*`, `histb_*`, `hix5hd2_*`.
- HNS/HCLGE/HNAE networking: `hclge_*`, `hnae3_*`, `hns3_*`, `hns_*`, with large command/descriptor/queue/control-plane layout coverage.
- Virtualization/arm64: `kvm_s2_mmu`, `kvm_arch`, `kvm_pgtable*`, `vgic_*`, `its_vm`, `host_mmu`, arm64 FPSIMD/GCS/FPMR contexts.
- RDMA/InfiniBand core: `ib_device_ops`, `ib_device`, `ib_qp`, `ib_cq`, `ib_mr`, `ib_flow*`, `ib_port_*`, `ib_uobject`, `ib_ucontext`.
- Sensor/IIO and HID/I2C userspace-facing ABI structs: `iio_*`, `hid_*`, `i2c_*`.

Dependencies and configuration cues:
- Heavy dependence on kernel primitive types and infra: `atomic_t`, `spinlock_t`, `mutex`, `list_head`, `work_struct`, `completion`, `wait_queue_head_t`, `kref`, `refcount_t`, `device`, `net_device`, `pci_dev`, `platform_device`.
- Endianness/ABI-sensitive fields are explicit via `__be16`, `__be32`, `__le16`, `__le32`, `__attribute__((packed))`, bitfields, flexible arrays, and zero-length arrays.
- Many layouts are architecture- or config-dependent: MM (`folio`, `page`), KVM/arm64 (`kvm_arch`, context structs), RDMA, GPIO chardev v2, HNS3/HCLGE command structs, SoC driver private structs.

Risks:
- Not a stable API source: field order and presence can change with kernel version/config.
- Manual edits would be high-risk; this file is normally generated from BTF and should stay mechanically derived.
- Bitfields, packed structs, endianness markers, and flexible arrays are especially easy to misread in BPF code.
- This chunk is only a partial view, so subsystem relationships are incomplete here; use visible definitions only.

Study notes:
- Treat this file as an index of “what kernel state can be named,” not “how the kernel works.”
- For BPF research, start from the subsystem you need and identify the minimal structs your probe must traverse.
- The most BPF-relevant material in this chunk is usually queue/descriptor state (`hclge_desc`, `hns3_desc`, `ib_wc`, `rpmsg_endpoint`, `fs_context`, `page`/`folio`) rather than large driver-private aggregates unless you are targeting that driver specifically.
- Because this is `arm64`, arm64-only execution context and KVM layout details here may not generalize to x86 equivalents.

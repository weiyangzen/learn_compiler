## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

This chunk is a generated kernel type/layout snapshot rather than handwritten logic. Its purpose is to expose arm64 Linux 6.14 enums, typedefs, unions, and struct layouts to libbpf/BPF-side code so probes can compile against concrete kernel ABI/type information without pulling full kernel headers at build time.

Important visible symbol groups:
- Memory/VM/workqueue enums: `vm_fault_reason`, `zone_*`, `wb_*`, `work_*`, `worker_*`, `wq_*`. These encode kernel state machines and flag bits that BPF tooling may decode from tracepoints or internal structs.
- Networking/XDP/XFRM/Xen enums: `xdp_action`, `xdp_mem_type`, `xdp_rss_hash_type`, `xfrm_attr_type_t`, `xenbus_state`, `xprt_transports`. These are ABI-relevant constants for packet, transport, and virtualization introspection.
- Fundamental ABI typedefs: `u8/u16/u32/u64/u128`, endian-tagged aliases (`__be16`, `__le32`, etc.), kernel scalar aliases (`pid_t`, `size_t`, `ktime_t`, `dma_addr_t`, `phys_addr_t`). These underpin every later layout.
- BPF-visible core structs: `__sk_buff`, `xdp_rxq_info`, `xdp_mem_info`, `sockptr_t`, `bpfptr_t`. These are especially important because BPF programs/read helpers depend on exact field order and width.
- Major kernel object layouts: `Qdisc`, `blk_mq_tag_set`, `device`, `Scsi_Host`, `dma_device`, `dma_chan`, `address_space`, `acpi_device`, `generic_pm_domain`, `gpio_chip`, `led_classdev`. These act as integration points across networking, block, DMA, PM, GPIO, ACPI, and driver subsystems.
- Firmware/binary-format structs: extensive `efi_*`, `acpi_*`, GPT (`gpt_header`, `gpt_entry`), TPM, Xen guest handle, RAID/MPI request/reply descriptors, and compression state (`ZSTD_*`, `LZ4_streamDecode_t`, `HUF_*`, `FSE_*`). These are highly layout-sensitive and often mirror wire/firmware formats.

Dependencies and integration role:
- The chunk is self-contained through heavy use of forward declarations plus typedef chains, then progressively builds larger subsystem structs on top of primitives.
- It integrates kernel internals with driver-specific data structures, making it possible for tracing tools to follow pointers across generic kernel objects into device-driver state.
- The file appears architecture- and kernel-version-specific; names like `arm64` and `vmlinux_614.h` suggest it is meant to match one concrete kernel/BTF universe.

Risks:
- Layout drift is the main risk: bitfields, unions, packed structs, zero-length/flexible arrays, and renamed colliding enum members (`___2`, `___3`) are all fragile across kernel releases.
- Many visible structs are internal kernel/driver types, not stable UAPI. Direct field assumptions outside CO-RE/BTF-aware access would be brittle.
- Endianness-tagged fields (`__be*`, `__le*`) and mixed firmware/wire structs mean consumers must not treat raw memory as host-endian scalars.
- This chunk is partial, so missing earlier macros/enum definitions may matter for full semantic interpretation.

Study notes:
- Read this file as a type dictionary, not behavior. The value is in field names, offsets, and flag values.
- Follow subsystem clusters rather than linearly: VM/workqueue, XDP/networking, EFI/ACPI/firmware, storage/RAID, DMA/PM, then driver-private structs such as `am65_cpsw_*`, `apple_dart*`, `admac_*`, `advk_pcie`, `ahci_*`.
- Prioritize structs that BPF programs commonly touch directly: `__sk_buff`, `device`, `Qdisc`, `Scsi_Host`, `xdp_rxq_info`, and PM/driver attachment objects.

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a partial kernel ABI/type snapshot for LoongArch-oriented `libbpf` tooling. It contains no behavior; its value is in mirroring kernel enums, typedefs, unions, bitfields, and struct layouts so BPF/user-space tracing code can compile against concrete kernel data shapes.

Important symbols and configuration visible here:
- Architecture-specific pieces include `perf_event_loongarch_regs`, `vvar_pages`, `__PAGE_SIZE = 16384`, and many LoongArch instruction/opcode enums such as `reg0i15_op`, `reg1i20_op`, `reg2i12_op`, `reg3_op`.
- Cross-subsystem constant sets are extensive: `perf_*`, `pci_*`, `pcie_*`, `scsi_*`, `xdp_*`, `skb_drop_reason`, `sock_flags`, `tcp_*`, `usb_*`, `xfrm_*`, `xfs_*`, `vm_*`, `zone_*`, `wq_*`, `trace_*`.
- ABI-width typedefs are defined explicitly (`u8/u16/u32/u64`, `__le*`, `__be*`, `size_t`, `ptrdiff_t`, `ktime_t`, `dma_addr_t`, `phys_addr_t`), which is critical for BPF CO-RE and packed firmware structs.
- Large storage / firmware / driver layouts dominate the latter half: MegaRAID and MPT3SAS families (`adapter_t`, `adapter_t___2`, `mraid_device_t`, `MPT3SAS_ADAPTER`, `MR_*`, `MPI2_*`, `MPI25_*`, `MPI26_*`), plus SCSI host state via `Scsi_Host`.
- Networking scheduler structures are also present: `Qdisc`, `Qdisc_ops`, `Qdisc_class_ops`, `sk_buff_head`, `qdisc_skb_head`, and stats structs.

Dependencies and integration role:
- The chunk depends heavily on forward declarations plus compiler layout controls like `__attribute__((packed))` and `__attribute__((mode(byte)))`.
- Many structs are layered on earlier typedefs and kernel primitives (`list_head`, locks, atomics, `device`, `work_struct`, `completion`, `wait_queue_head_t`), so this header acts as a single flattened dependency surface.
- In practice, this kind of header is the compile-time contract between BPF probes and live kernel memory layouts, especially for storage, networking, MM, perf, and PCI tracing.

Risks:
- This is layout-sensitive code. Packed structs, unions, bitfields, endian-tagged fields, and descriptor formats are easy to misuse if a probe assumes the wrong kernel version or field interpretation.
- Generator collision suffixes like `___2` indicate renamed duplicates, so enum names are not always semantically clean; use values and surrounding context carefully.
- Very large driver structs such as `MPT3SAS_ADAPTER`, `MR_PD_INFO`, `MR_FW_RAID_MAP_*`, and request/reply descriptor unions are especially fragile for CO-RE field access.
- The chunk is only a partial view of the file, so relationships outside this range should not be assumed.

Study notes:
- For LoongArch-specific tracing, start with `perf_event_loongarch_regs` and the opcode enums; they are the clearest architecture hooks in this slice.
- For storage probes, focus on the MegaRAID / MPI / MPT3SAS request, reply, RAID-map, and adapter structs; they expose most of the firmware-driver boundary.
- For traffic-control or networking scheduler work, `Qdisc` and `Qdisc_ops` are the key integration structs in this chunk.
- Prefer tracing stable top-level fields and enums over deep packed protocol members unless exact firmware ABI decoding is required.

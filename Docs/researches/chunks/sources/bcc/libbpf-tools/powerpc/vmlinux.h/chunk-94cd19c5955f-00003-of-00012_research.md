## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is a generated kernel type/ABI surface for PowerPC, not handwritten library logic. Its purpose is to mirror kernel BTF/type layouts so `libbpf-tools` programs can compile CO-RE-aware BPF code against concrete kernel structs, enums, unions, and typedef aliases without depending on full kernel headers at build time.

Important symbols in this slice are the type families rather than algorithms:
- Primitive/kernel aliases: dense `typedef` coverage for fixed-width ints, kernel scalar aliases, endian-tagged integers, filesystem types, lock wrappers, and userspace-visible structs like `sigset_t`, `timespec64`, `mq_attr`, `open_how`.
- PowerPC/arch ABI: `user_pt_regs`, `pt_regs`, `__arch_ftrace_regs`, `mm_context_t`, OPAL error/event structs, and PowerPC page-table/register wrappers (`pgd_t`, `pte_t`, `pmd_t`, `pud_t`).
- Core kernel object model: `device`, `kobject`, `inode`, `file`, `address_space`, `block_device`, `Scsi_Host`, ATA/AHCI types, wait/lock primitives, work/timer/completion structs.
- Networking and packet contexts: `sk_buff`, `sock`, `sock_common`, `Qdisc`, `xdp_md`, `xdp_buff`, `bpf_sock`, `bpf_flow_keys`, plus tc/qdisc and socket-layer supporting types.
- BPF ABI surface: `union bpf_attr`, `bpf_map`, `bpf_prog`, `bpf_link`, `bpf_map_ops`, `bpf_link_ops`, verifier-facing types like `bpf_reg_state`, `bpf_func_state`, `bpf_insn_aux_data`, and context-conversion glue in `bpf_ctx_convert`.
- Binary/compression/tooling-relevant structs: FSE/HUF/LZ4/ZSTD decode state structs and EFI/GPT/DVD/TPM layout structs, which matter for exact binary layout rather than behavior.

Dependencies are almost entirely intra-header. Many structs here rely on forward declarations and enums defined elsewhere in `vmlinux.h` or outside this chunk, for example kernel subsystems (`task_struct`, `net_device`, `module`, `vm_area_struct`) and enum types such as BPF attach/prog kinds, ATA policies, block-layer states, and ZSTD internal enums. This means the chunk is not meaningful as a standalone header; its value is as one segment of a full generated type database.

Its integration role is broad but specific: it provides the structural contracts BPF programs and low-level tracing tools need when reading kernel memory, accessing context fields, or matching syscall/map/program ABI layouts on PowerPC. The concentration of BPF-facing structs in the latter part of the chunk suggests this file is especially important for tracing, packet inspection, map/program introspection, and verifier-compatible field access.

Risks and caveats:
- Layout sensitivity is the main risk. Bitfields, packed structs, zero-length/flexible trailing arrays, endian-tagged fields, and architecture-sized aliases make accidental reuse outside CO-RE/BTF contexts brittle.
- This file is kernel-version-specific. Any consumer that assumes stability of field order, padding, or presence across kernels can break silently.
- Several large subsystem structs (`sk_buff`, `sock`, `bpf_prog_aux`, `Qdisc`, block-layer types) are partial dependency hubs; reading them without the rest of the header can hide required enums or related helper types.

Study notes:
- Read this as an ABI map, not implementation code.
- For BPF work, anchor on `union bpf_attr`, `bpf_map`, `bpf_prog`, `bpf_link`, `bpf_ctx_convert`, `__sk_buff`, `xdp_md`, and `pt_regs`.
- For kernel-subsystem tracing, the useful clusters in this chunk are networking (`sk_buff`/`sock`), block I/O (`bio`, `request_queue`, `blk_mq_*`), storage (`Scsi_Host`, `ata_*`, `ahci_*`), and VFS (`inode`, `file`, `address_space`).

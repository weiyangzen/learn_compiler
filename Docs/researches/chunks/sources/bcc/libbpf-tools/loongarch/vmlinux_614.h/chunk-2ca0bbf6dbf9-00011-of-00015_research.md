## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

**Purpose**  
This chunk is part of an auto-generated kernel type snapshot header for LoongArch, likely emitted from kernel BTF for `libbpf`/BCC tooling. It does not implement behavior; it preserves C type layouts, field names, bitfields, flexible arrays, callback signatures, and packing so eBPF-side code can compile against kernel structure definitions and reason about offsets.

**Important symbols and configuration visible here**  
The visible slice is a broad cross-section of kernel ABI surface rather than one subsystem:
- Filesystem/Btrfs: `scrub_ctx`, `send_ctx`, `share_check`.
- SCSI/storage: `scsi_cmnd`, `scsi_device`, `scsi_disk`, `scsi_host_template`, `sg_*` types.
- Networking/SCTP: `sctp_association`, `sctp_transport`, `sctp_chunk`, `sctp_sock`, `sctp_stream*`.
- Security/seccomp/LSM/SELinux: `seccomp_filter`, `seccomp_notif*`, `security_hook_list`, `security_list_options`, `selinux_state`, `sidtab`.
- Core kernel/process state: `signal_struct`, `super_block`, `super_operations`, `task_struct`, `thread_struct`.
- Crypto/hash/cipher interfaces: `shash_alg`, `sig_alg`, `skcipher_alg`.
- Device/driver frameworks: `spi_controller`, `spi_device`, `spi_mem_op`, `tb_*` Thunderbolt types, `stmmac_*` Ethernet driver structs.
- Audio UAPI/kernel structs: large `snd_*` family including PCM/compress/control/timer interfaces.
- Traffic control/offload: `tc_action`, `tc_action_ops`, `tc_*_offload`, `tcf_block`.

Notable ABI-sensitive patterns:
- Extensive bitfields: e.g. `scsi_device`, `sctp_chunk`, `sfp_eeprom_base`, `task_struct`.
- Flexible array members: e.g. `data[0]`, `stream_status[0]`, `inserted_transfers[0]`.
- Packed wire/UAPI structs: e.g. `sctp_paddrparams`, `sctp_signed_cookie`, Thunderbolt DROM/XDomain headers.
- Many function-pointer vtables defining subsystem contracts: `super_operations`, `spi_controller_mem_ops`, `stmmac_ops`, `tb_cm_ops`, `tc_action_ops`.

**Dependencies and integration role**  
This header depends on many kernel base types already declared elsewhere in the same generated file: `struct list_head`, `atomic_t`, `spinlock_t`, `ktime_t`, `work_struct`, `timer_list`, `device`, `sock`, `inode`, `page`, `sk_buff`, and many enums. Integration-wise, these declarations let BPF/libbpf tools compile field accesses against concrete kernel layouts for this exact arch/version pair; the header is an ABI description layer between tracing programs and the running kernel.

**Risks**  
- High layout fragility: this file is only valid for the kernel/arch/BTF version it was generated from. `task_struct`, `thread_struct`, `super_block`, `scsi_device`, `stmmac_priv`, etc. are especially offset-sensitive.
- Bitfields and packed structs are easy to misuse from BPF/C if code assumes portable layout rules.
- Flexible-array members and unions mean visible size is contextual; consumers must not infer full allocation sizes from the declaration alone.
- This chunk is declaration-only. Any behavioral conclusions about scheduling, SCTP, seccomp, SPI, or Thunderbolt logic would require corresponding `.c` files, which are not visible here.
- LoongArch-specific content is present in `thread_struct` and related task state, so cross-arch assumptions would be unsafe.

**Study notes**  
Read this file as a type map, not as executable logic. For research, focus on:
- Stable anchor structs BPF programs commonly traverse: `task_struct`, `super_block`, `sock`-adjacent SCTP structs, `scsi_cmnd`, `spi_controller`, `stmmac_priv`.
- Vtable structs to understand subsystem extension points: `super_operations`, `scsi_host_template`, `spi_controller_mem_ops`, `stmmac_ops`, `tb_cm_ops`, `tc_action_ops`.
- UAPI-facing layouts (`sg_io_hdr`, `sg_io_v4`, many `snd_*`, `seccomp_notif*`, `statx`) because they matter for binary compatibility and tracing decoded ioctl/syscall payloads.
- Any tool using this header should treat it as generated kernel ABI material and regenerate it when the target kernel changes.

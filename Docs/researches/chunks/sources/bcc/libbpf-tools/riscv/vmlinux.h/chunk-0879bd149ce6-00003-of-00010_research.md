## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

**Purpose**  
This chunk is a large slice of kernel type/layout declarations for the RISC-V `vmlinux.h` used by libbpf-style tooling. It is mostly ABI/layout data: structs, unions, bitfields, packed firmware tables, kernel object models, and BPF-visible contexts. There is essentially no executable logic here; the value is in exact field layout.

**Important symbols and configuration visible here**  
The chunk spans several major type families:

- **Firmware / platform ABI**
  - `dvd_authinfo`, `dvd_struct`, `dvd_layer`, `rpc_state`
  - Extensive **EFI** types: `efi_guid_t`, `efi_runtime_services_t`, `efi_system_table_t`, `efi_loaded_image_t`, `efi_memory_desc_t`
  - Extensive **ACPI** types: `acpi_device`, `acpi_resource`, `acpi_table_*`, `acpi_walk_state`, `acpi_namespace_node`, `acpi_object_*`, `aml_resource_*`
  - Many of these use `__attribute__((packed))`, explicit-width integers, bitfields, and trailing flexible/zero-length arrays.

- **Kernel core object model / synchronization**
  - `device`, `kobject`, `mutex`, `spinlock_t`, `seqlock_t`, `completion`, `wait_queue_head_t`, `work_struct`, `timer_list`
  - Filesystem / MM bases: `file`, `inode`, `address_space`, `backing_dev_info`
  - Networking / queuing bases: `sock`, `sk_buff`, `Qdisc`, `Qdisc_ops`

- **Storage / driver subsystems**
  - SCSI / ATA / AHCI: `Scsi_Host`, `ata_host`, `ata_port`, `ata_link`, `ata_device`, `ata_port_operations`, `ahci_host_priv`, `ahci_port_priv`
  - Block layer: `bio`, `bio_vec`, `bio_set`, `blk_mq_*`, `block_device`, `block_device_operations`, `bfq_*`

- **Compression / crypto internals**
  - Zstd state types: `ZSTD_CCtx`, `ZSTD_DCtx`, `ldmState_t`, `seqState_t`
  - Crypto algorithm registration/request types: `crypto_alg`, `aead_alg`, `ahash_alg`, `akcipher_alg`, `acomp_alg`, request structs

- **RISC-V architecture state**
  - `__riscv_*_ext_state`, `__riscv_v_ext_state`, `user_regs_struct`, `pt_regs`
  - These are especially relevant for probe/perf-event BPF programs on RISC-V.

- **BPF-facing ABI and verifier/runtime internals**
  - Program contexts: `__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_sock_addr`, `bpf_sock_ops`, `sk_msg_md`, `bpf_perf_event_data`, `bpf_raw_tracepoint_args`, `bpf_sysctl`, `bpf_sockopt`, `sk_reuseport_md`, `bpf_sk_lookup`
  - Kernel-side paired contexts: `*_kern` forms and the mapping table `bpf_ctx_convert`
  - Userspace syscall ABI: giant `union bpf_attr`
  - Map/program metadata: `bpf_map`, `bpf_array`, `bpf_htab`, `bpf_dtab`, `bpf_prog_array`, `bpf_link`, `bpf_iter_*`
  - Verifier state: `bpf_reg_state`, `bpf_func_state`, `bpf_insn_aux_data`, `bpf_call_arg_meta`, `bpf_func_proto`

**Dependencies and relationships visible in this chunk**  
- The file relies heavily on **forward declarations** (`struct sock`, `struct device`, `struct acpi_namespace_node`, etc.) and previously-defined primitive/kernel typedefs from earlier parts of `vmlinux.h`.
- Many declarations are tightly coupled:
  - `Qdisc` <-> `Qdisc_ops` / `Qdisc_class_ops`
  - `device` <-> `kobject` / `dev_pm_info` / `device_driver`
  - `ata_port` <-> `ata_link` / `ata_device` / `ata_port_operations`
  - `sock` <-> `sk_buff` / `socket_lock_t`
  - `bpf_*` user contexts <-> kernel contexts through `bpf_ctx_convert`
  - `bpf_map` is embedded by concrete map types (`bpf_array`, `bpf_htab`, `bpf_dtab`, `bpf_arena`, `bpf_cgroup_storage_map`)

**Integration role**  
For libbpf tools, this chunk primarily provides **field offsets and type shapes** needed for CO-RE relocation and for compiling BPF programs against kernel structs on RISC-V. The most practically important visible areas are:

- `pt_regs` / `user_regs_struct` for kprobes, uprobes, perf events
- `__sk_buff`, `xdp_md`, `bpf_sock*`, `sk_msg_md`, `bpf_flow_keys` for networking programs
- `union bpf_attr` and `bpf_map` family for tooling that reasons about BPF syscalls/maps
- `device`, `sock`, `sk_buff`, `bio`, `ata_*`, `acpi_*` when tracing kernel internals

**Risks / gotchas**
- This is a **partial chunk** of a much larger generated header, so some types/functions are incomplete here.
- Heavy use of **bitfields**, **packed structs**, **mixed 32/64-bit EFI unions**, and **zero-length/flexible arrays** means layout sensitivity is high.
- Many declarations are **internal kernel structs**, not stable UAPI. Field presence/order can vary across kernel versions.
- For BPF consumers, using deep internal structs like `sock`, `sk_buff`, `device`, `ata_*`, or verifier internals is higher-risk than using canonical BPF context structs.
- The visible `union bpf_attr` is especially ABI-sensitive: command-specific layouts share the same union storage.

**Study notes**
- Treat this chunk as a **layout catalog**, not logic.
- Best entry points for understanding practical use:
  - `pt_regs` and `user_regs_struct`
  - `__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_flow_keys`
  - `union bpf_attr`
  - `bpf_map` plus concrete map structs (`bpf_array`, `bpf_htab`, `bpf_dtab`)
  - `bpf_reg_state` / `bpf_func_state` if studying verifier internals
- The ACPI/EFI portions are useful if tracing firmware/resource parsing, but they are mostly table-schema definitions rather than active control flow.

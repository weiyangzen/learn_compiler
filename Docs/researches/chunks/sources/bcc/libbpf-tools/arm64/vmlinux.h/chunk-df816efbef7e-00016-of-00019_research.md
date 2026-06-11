## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

This chunk is a generated kernel type snapshot, not handwritten implementation. In `libbpf-tools`, `vmlinux.h` provides BTF-derived C type definitions so BPF programs can compile and perform CO-RE-style field access against arm64 kernel layouts. The visible range is a broad mid-file slice covering kernel structs from roughly `smsc911x_*` through `tiocl_selection`, with no executable logic, only ABI/layout declarations.

**Purpose and integration role**
- Acts as the type bridge between BPF code and live kernel memory.
- Encodes arm64-specific struct layouts, unions, bitfields, packed attributes, and callback signatures.
- Supports probes that inspect kernel subsystems without vendoring full kernel headers.

**Important visible symbol families**
- ALSA/ASoC audio core: `snd_card`, `snd_pcm*`, `snd_compr*`, `snd_soc_*`, `snd_soc_tplg_*`, `snd_timer*`.
  - These are rich ABI surfaces: PCM/compressed-stream runtime state, DAI/component ops tables, topology blobs with `__le32`/`__attribute__((packed))`.
- Device-bus/storage/flash: `spi_controller`, `spi_device`, `spi_mem*`, `spi_nor*`, `spmi_*`, `sst25l_flash`.
  - Important for tracing transfers, flash operations, controller capabilities, and per-op callbacks.
- Filesystem/memory/core kernel: `squashfs_*`, `super_block`, `super_operations`, `swap_*`, `srcu_*`, `task_struct`, `thread_struct`, `stat*`, `sysinfo`.
  - High-value for syscall, VFS, scheduler, and memory-management introspection.
- Networking and RPC: `socket`, `sock_*`, `tcp_sock`, `tcp_info`, `svc_*`, `switchdev_*`, `tc_*`.
  - Includes many protocol/runtime structs and classifier/offload ABI structs that BPF tools often read.
- Secure/firmware/platform interfaces: `tee_*` ioctl structs, extensive `tegra_*`, `ti_sci_*`, `thermal_*`, `timer_*`, `sysc*`.
  - These are strongly layout-sensitive and frequently contain nested ops tables, MMIO metadata, firmware message formats, and device-private state.

**Dependencies**
- Depends on the kernel’s BTF/type universe, not normal modular header hygiene.
- Heavily references other kernel types already declared elsewhere in `vmlinux.h`: `struct device`, `struct file`, `struct list_head`, `struct mutex`, `struct clk`, `struct regmap`, `struct sk_buff`, `struct net_device`, etc.
- Uses kernel integer/endianness typedefs such as `__u32`, `__le32`, `u64`, plus packed/bitfield layout that must match the running kernel.

**Risks**
- Version skew is the main risk: any BPF program using these fields assumes the target kernel’s BTF/layout matches this generated header closely enough.
- This file is architecture-specific; arm64 offsets/packing can differ from x86 or other generated `vmlinux.h` variants.
- Packed structs and bitfields are especially fragile for manual reinterpretation, for example `snd_compr_*`, `snd_soc_tplg_*`, `tee_ioctl_*`, `tcp_info`, `tc_*`.
- Many visible structs are driver-private state (`tegra_*`, `sunxi_*`, `stm32_*`, `spi_qup`, `sun6i_spi`) and are less stable than syscall-facing ABIs.
- Because this is only a chunk, you cannot safely infer which of these types are actually consumed by subset A’s BPF programs.

**Study notes**
- Treat this file as a lookup table for field names and layouts, not as behavior documentation.
- For research, group types by subsystem rather than reading linearly; the chunk is alphabetic and spans unrelated domains.
- Prioritize stable/user-visible ABI structs first (`statx`, `tcp_info`, `tee_ioctl_*`, `snd_pcm_*`, `snd_soc_tplg_*`), then kernel-internal runtime structs if a probe reads them.
- If a BPF program references any of these structs, verify exact field names and nesting here before assuming upstream kernel-header definitions apply.

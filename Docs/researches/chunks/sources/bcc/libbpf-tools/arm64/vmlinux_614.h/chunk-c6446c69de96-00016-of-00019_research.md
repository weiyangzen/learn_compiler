## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

This chunk is a type-layout slice of a large kernel header, not hand-written logic. Its visible purpose is to expose exact kernel `struct`/`union` definitions, callback tables, and wire-format records for an arm64 Linux 6.14 build. In a `libbpf-tools` context, the integration role is ABI description: BPF/C code can compile against concrete field layouts for CO-RE-style field access, tracing, and binary interface matching.

Important symbol clusters in this slice:
- ALSA/core audio: `snd_card`, `snd_pcm*`, `snd_compr*`, `snd_ctl_*`, `snd_timer*`, `snd_dma_buffer`, `snd_pcm_runtime`, `snd_pcm_substream`.
- ASoC/topology: `snd_soc_card`, `snd_soc_component_driver`, `snd_soc_dai*`, `snd_soc_dapm_*`, `snd_soc_tplg_*`.
- SPI/flash: `spi_controller`, `spi_device`, `spi_mem*`, `spi_nor*`.
- Filesystem/storage: `squashfs_*`, `super_block`, `super_operations`, swap/suspend structs.
- Networking/socket/TCP: `socket`, `sock_*`, `tcp_sock`, `tcp_info`, `tc*` traffic-control structures.
- SoC/vendor driver state: many `tegra_*`, `ti_sci_*`, `stm32_*`, `sunxi_*`, `spmi_*`, `thermal_*`, `tee_*` private driver structs.

Dependencies are pervasive and cross-subsystem. Visible structs embed or reference core kernel primitives such as `struct device`, `list_head`, `mutex`, `spinlock_t`, `wait_queue_head_t`, `completion`, `work_struct`, `regmap`, `clk`, `gpio_desc`, `irq_domain`, `dma_chan`, `file`, `inode`, `net_device`, and `module`. Many ops tables (`*_ops`) are effectively vtables that bind subsystem core code to driver implementations.

ABI and tooling-relevant details:
- Many structs are layout-sensitive and annotated with `__attribute__((packed))`, especially ioctl/topology/task records like `snd_compr_avail`, `snd_compr_task`, `snd_soc_tplg_dai`, `ti_sci_*_req/resp`.
- Endianness is explicit in many wire/storage records via `__le*` and `__be*`.
- Zero-length/flexible trailing arrays are common (`[0]`), so size must be computed carefully from headers plus payload.
- Multiple compat/32-bit mirrors exist (`snd_ctl_elem_info32`, `snd_pcm_status32`, `snd_timer_info32`, etc.), signaling userspace ABI translation concerns.
- Several structs are clearly ioctl or firmware message payloads: `tee_ioctl_*`, `ti_sci_msg_*`, `tcp_info`, `statx`, `snd_*` control/runtime structs.

Risks:
- This file is kernel-version-specific; even field reordering or padding changes can break BPF probes or binary parsers that assume fixed offsets.
- Private driver-state structs (`tegra_*`, `sunxi_*`, `stm32_*`, etc.) are especially unstable compared with formal uAPI structs.
- Packed records and mixed-width compat variants make alignment mistakes easy.
- Callback-heavy structs should not be treated as stable semantic contracts beyond field presence/layout.

Study notes:
- Separate stable uAPI-like records from internal runtime state. Examples of relatively interface-like records here are `tcp_info`, `statx`, `tee_ioctl_*`, `snd_ctl_*`, `snd_pcm_*params/status*`, `ti_sci_msg_*`.
- Treat `*_ops` structs as subsystem extension points; they explain control flow even without function bodies.
- For BPF research, the highest-value fields are usually runtime state holders (`task_struct`, `tcp_sock`, `snd_pcm_runtime`, `spi_nor`, `thermal_zone_device`) plus their embedded counters/flags.
- Because this is only a chunk, conclusions should stay at layout/ABI level; behavior depends on code outside the visible excerpt.

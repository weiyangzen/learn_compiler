## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

This chunk is a generated kernel type snapshot, not handwritten logic. Its purpose is to expose concrete Linux 6.14 arm64 struct layouts, bitfields, enums, and callback signatures to libbpf/BPF-side code that needs compile-time knowledge of kernel data structures.

- Important symbol clusters:
  - `regmap*`, `regulator*`: generic register-map and power-regulator core objects, including bus/config/IRQ/cache ops tables.
  - `request`, `request_queue`, `rq_qos*`, `scsi_*`: block layer and SCSI request/data-path layouts.
  - `ring_buffer*`, `rpc_*`, `rpmsg_*`, `rproc_*`: tracing, SunRPC transport, remoteproc, and RPMsg framework internals.
  - `rockchip_*`, `renesas_*`, `rk*`, `rz*`, `s3c*`, `samsung_*`, `sdhci_*`: SoC/vendor driver-private state for clocks, pinctrl, PHY, MMC/SD, I2C, SPI, watchdog, PM domains, etc.
  - `scmi_*`, `scpi_*`, `scp*`, `scpsys*`: firmware-management interfaces, protocol messages, event/transport plumbing, and power/perf/clock domains.
  - `sched_*`, `rq`, `rt_*`, `root_domain`: scheduler core state.
  - `seccomp*`, `security_hook_list`, `signal_*`, `shmem_*`: security, signal, and shared-memory internals.

- Dependencies/configuration visible here:
  - Heavy use of function-pointer ops tables (`*_ops`, `*_proto_ops`, `*_driver`, `*_template`) shows framework-style kernel subsystems.
  - Many structs embed kernel core primitives: `spinlock_t`, `mutex`, `wait_queue_head_t`, `work_struct`, `list_head`, `rb_root`, `kref`, `completion`, `atomic_t`.
  - ABI-sensitive layout details are explicit: bitfields, flexible arrays, packed structs (`resume_swap_area`, `screen_info`), endianness-qualified fields (`__le*`, `__be*`).

- Integration role:
  - This header is the glue between BPF/libbpf tooling and kernel internals. BPF code can read these structs from kernel memory or rely on their declared member names/types for CO-RE relocations.
  - The chunk especially covers driver-private data and subsystem core structs that are useful for observability, but are not stable UAPI.

- Risks:
  - Very high kernel-version/config sensitivity: offsets, padding, optional fields, and even struct existence can change across kernel releases or config combinations.
  - Bitfields and packed/endian-tagged protocol structs are easy to misread from BPF if code assumes host-native layout carelessly.
  - Many private driver structs (`rockchip_*`, `samsung_*`, `sdhci_*`, etc.) are implementation details, so probes against them are brittle.
  - This partial chunk has declarations only; behavior depends on code elsewhere, so callback semantics cannot be proven from this file alone.

- Study notes:
  - Treat this as an ABI map. The highest-value entries are the subsystem root structs plus their ops tables: `regmap`, `request_queue`, `rpc_xprt`, `scmi_protocol_handle`, `rproc`, `sdhci_host`, `scsi_device`, `rq`.
  - For BPF work, prefer stable/common core structs over vendor driver-private ones unless the probe is tightly scoped to a known kernel build.
  - When tracing firmware or device frameworks, follow the object graph: controller/context struct -> child device/domain structs -> ops table -> protocol/request/message structs.

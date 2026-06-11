## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This is a generated kernel type header, not executable logic. In `libbpf-tools`, its role is to expose LoongArch kernel BTF-derived layouts so BPF programs can compile against concrete kernel structs and use CO-RE relocations. This chunk is a mid-file slice covering a very broad swath of kernel ABI surface rather than one subsystem implementation.

Important symbols in this slice are the struct definitions that form stable or semi-stable observation points for BPF:
- Kernel object/model types: `device`, `device_node`, `device_link`, `dev_pm_ops`, `config_item`, `config_group`, `configfs_*`, `ctl_table*`, `dentry`, `cred`.
- Scheduling/power types: `cpufreq_driver`, `cpufreq_policy`, `cpuidle_device`, `cpuidle_driver`, `cpuset`, `devfreq*`, `em_perf_*`.
- Crypto and DMA families: `crypto_*`, `dma_buf*`, `dma_fence*`, `dma_device`, `dma_chan`, `dma_map_ops`.
- Graphics/display ABI: large `drm_*` family including `drm_driver`, `drm_file`, `drm_framebuffer`, `drm_connector*`, `drm_crtc*`, `drm_plane*`, `drm_gem_object`, `drm_gpuvm*`.
- Networking/admin ABI: `ethtool_*`, `ethnl_*`, `devlink_*`, `dst_entry`, `dst_ops`.
- Storage/filesystem/driver-facing structs: `dm_*`, `dio*`, `dquot*`, `efi*`, `ehci_*`, `dwc2_*`, `e1000_*`, `dw_i2c_dev`.

Dependencies are entirely on kernel-declared types and callback conventions. Many structs embed other kernel core types (`list_head`, `rb_node`, `kobject`, `work_struct`, `mutex`, `spinlock_t`, `completion`, `wait_queue_head_t`) and expose callback tables via function pointers (`*_ops`, `*_funcs`). That makes this header a dependency aggregator for BPF-side field access, not an implementation dependency graph in the normal C sense.

Integration role: this file lets BPF tooling inspect or attach to kernel subsystems using exact field offsets for the target architecture/kernel build. The suffix-disambiguated names such as `console___2`, `controller___2`, `e1000_hw___2`, `e1000_hw___3`, and `dentry__safe_trusted` show BTF name collision handling and “safe” synthetic views. Those names matter because BPF code must reference the exact generated identifier, not the conceptual kernel type name.

Risks:
- Layout drift across kernel versions is the main hazard; even small field reorderings can break non-CO-RE assumptions.
- This file is architecture- and build-specific; using the LoongArch header for another target would be invalid.
- The many `compat_*`, ioctl, and protocol structs (`dm_ioctl`, `drm_mode_*`, `ethtool_*`, `efi_*`) are ABI-sensitive; packing, endianness markers (`__be*`, `__le*`), and flexible arrays must be treated exactly.
- Duplicate/suffixed type names can confuse readers and code generation if you assume upstream source names instead of generated BTF names.
- Because this is only a partial chunk, subsystem coverage here is broad but incomplete; relationships to helpers/macros/enum values elsewhere in the header are not visible.

Study notes:
- Read this as a type catalog. Group by subsystem rather than linearly.
- Prioritize structs with callback tables and externally visible ABIs; those are the most useful anchors for tracing and BPF probes.
- When writing BPF against this header, confirm whether a field lives on the base type or one of the suffixed variants.
- Pay attention to embedded synchronization primitives and list/rb-tree members; they often indicate lifetime and traversal patterns even when function bodies are absent.

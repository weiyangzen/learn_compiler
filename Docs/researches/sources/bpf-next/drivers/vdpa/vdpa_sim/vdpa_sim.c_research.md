# Research: sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim.c`
Purpose: reusable vDPA simulator core implementing generic queue state, IOTLB handling, DMA map/set_map paths, worker execution, config storage, and common vDPA config ops for simulated devices.

Important symbols/configuration: module params `batch_mapping`, `max_iotlb_entries`, and `use_va` switch between `dma_map` vs `set_map` style backends and VA binding; `vdpasim_create()` allocates the simulated device and backing IOTLBs; `vdpasim_work_fn()` runs device-class-specific `work_fn`; `vdpasim_do_reset()` resets queues/IOTLBs/status/generation.

Dependencies/integration: used by `vdpa_sim_blk.c` and `vdpa_sim_net.c`, with per-device behavior injected through `struct vdpasim_dev_attr`. It relies heavily on `vringh`, `vhost_iotlb`, and core vDPA APIs.

Risks: `use_va` requires working MM binding and only makes sense with on-chip-IOMMU-style semantics; there are two config-op tables (`vdpasim_config_ops` vs `vdpasim_batch_config_ops`) with materially different mapping interfaces; queue state handling only stores split-ring `avail_index`; pending kicks are deferred until `resume()` if `DRIVER_OK` is set but `running` is false.

Study notes: the simulator can emulate both map-by-range (`set_map`) and incremental DMA map/unmap backends, which makes it a good reference for vDPA core expectations around address-space management.

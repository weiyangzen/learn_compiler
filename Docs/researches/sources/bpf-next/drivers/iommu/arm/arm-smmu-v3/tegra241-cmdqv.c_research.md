# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/tegra241-cmdqv.c

Source group: `group-002047-0cc8e967181b`
Grouped report: `Docs/researches/groups/group-002047-0cc8e967181b_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/tegra241-cmdqv.c`

- `Purpose:` NVIDIA Tegra241 SMMUv3 extension providing CMDQ virtualization (`CMDQV`): multiple virtual interfaces (`VINTF`) and virtual command queues (`VCMDQ/LVCMDQ`) for both in-kernel use and iommufd-managed userspace acceleration.
- `Important symbols/config:` Module params `disable_cmdqv` and `bypass_vcmdq` control fallback/debug behavior. Register definitions describe the CMDQV global block, per-VINTF state, per-VCMDQ state, and VINTF-local logical queue windows.
- `Key structs:` `tegra241_cmdqv` embeds `arm_smmu_device`; `tegra241_vintf` embeds `arm_vsmmu`; `tegra241_vcmdq` embeds `iommufd_hw_queue` plus an `arm_smmu_cmdq`; `tegra241_vintf_sid` embeds `iommufd_vdevice` for virtual SID replacement.
- `Kernel integration role:` `tegra241_cmdqv_impl_ops` plugs into v3 via `get_secondary_cmdq`, `device_reset`, `device_remove`, `hw_info`, `get_viommu_size`, and `vsmmu_init`. For kernel traffic, `tegra241_cmdqv_get_cmdq()` load-balances supported TLBI/ATC commands across enabled VINTF0 logical queues instead of the base SMMU CMDQ.
- `Userspace integration:` The file exposes a viommu model to iommufd. Userspace can allocate VINTFs, mmap their register page, create logical VCMDQs backed by user-provided physical queue memory, and program virtual SID mappings. The ops tables (`tegra241_cmdqv_viommu_ops`) are the userspace entry point.
- `Error handling/reset:` `tegra241_cmdqv_isr()` reports per-VINTF/LVCMDQ errors; VINTF0 errors are recovered in-kernel by reusing `__arm_smmu_cmdq_skip_err()`, while user VINTFs emit viommu events. Reset/init paths carefully deinit/map/unmap queues in required HW order and flush stale ATC timeout state with a fallback `CMD_SYNC`.
- `Dependencies:` Depends on the v3 header and common queue helpers, iommufd viommu/hw-queue abstractions, platform resources/IRQs, and optional debugfs.
- `Risks:` The file assumes strict hardware ordering rules for mapping/unmapping LVCMDQs and serializes user operations with `lvcmdq_mutex`; violating these rules can strand hardware state. The queue selection logic for kernel-issued commands is explicitly temporary/load-balancing oriented, not a strong scheduling policy. Userspace paths trust physical queue backing/alignment checks to prevent invalid hardware programming.
- `Study notes:` Read probe/setup first, then `tegra241_cmdqv_get_cmdq()`, then VINTF/VCMDQ init/deinit ordering, then iommufd-specific VINTF/LVCMDQ/SID creation.

# Research: sources/bpf-next/drivers/accel/habanalabs/common/habanalabs_drv.c

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/habanalabs_drv.c`
- Purpose: top-level HabanaLabs kernel driver entrypoint. It binds PCI devices, registers the DRM accel device, exposes file operations/ioctls, and owns module init/exit plus suspend/resume/reset glue.
- Important symbols/config: module params `timeout_locked`, `reset_on_lockup`, `memory_scrub`, `boot_error_status_mask`; PCI ID table for Goya/Gaudi/Gaudi2 variants; `hl_driver`, `hl_fops`, `hl_pci_driver`; per-device setup via `set_driver_behavior_per_device`, `copy_kernel_module_params_to_device`, `fixup_device_params`.
- Dependencies: DRM accel/DRM core, PCI core, global minor allocator via `idr`, ASIC hooks through `hdev->asic_funcs`, and many lifecycle helpers declared elsewhere (`hl_device_init/fini`, `hl_ctx_create`, `hl_mmap`, reset/suspend/resume helpers).
- Integration role: `hl_pci_probe()` creates `hl_device`, identifies ASIC/revision, copies module policy into device state, allocates a device ID, then calls `hl_device_init()`. Open paths split between DRM compute (`hl_device_open`) and a separate control char-device path (`hl_device_open_ctrl`).
- Risks: `create_hdev()` ignores the return value of `fixup_device_params(hdev)` even though it can return `-EINVAL` for invalid firmware component combinations; open gating is heavily stateful (`is_in_dram_scrub`, `compute_ctx_in_release`, `is_compute_ctx_active`) so bugs here can manifest as spurious `-EAGAIN`/`-EBUSY`.
- Study notes: this file is the control-plane map for the whole driver. Follow from `hl_pci_probe` into `hl_device_init`, and from `hl_device_open` into context creation and ioctl handling.

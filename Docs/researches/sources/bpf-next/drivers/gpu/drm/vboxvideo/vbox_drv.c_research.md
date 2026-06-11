# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_drv.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_drv.c`
- Purpose: top-level PCI/DRM driver registration, probe/remove/shutdown, and PM hooks for `vboxvideo`.
- Important symbols: module parameter `vbox_modeset`; `pciidlist`; `vbox_pci_probe/remove/shutdown`; PM callbacks `vbox_pm_suspend/resume/freeze/thaw/poweroff`; DRM driver struct `driver`; PCI driver `vbox_pci_driver`.
- Dependencies/configuration: uses DRM managed device allocation, fbdev TTM helpers, atomic shutdown helpers, and internal init stages `vbox_hw_init`, `vbox_mm_init`, `vbox_mode_init`, `vbox_irq_init`.
- Integration role: orchestrates driver bring-up and teardown; all subsystem-specific code hangs off this file’s probe sequence.
- Risks: error path ordering matters because `vbox_mm_init` and `vbox_mode_init` are not fully symmetric in cleanup labels; PM resume only re-enables PCI and resumes mode config, so hardware state restoration relies on deeper helpers.
- Study notes: probe rejects unsupported hosts early via `vbox_check_supported(VBE_DISPI_ID_HGSMI)` and removes conflicting apertures before DRM allocation.

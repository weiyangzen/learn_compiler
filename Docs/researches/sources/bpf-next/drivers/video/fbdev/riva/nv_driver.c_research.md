# Research: sources/bpf-next/drivers/video/fbdev/riva/nv_driver.c

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/nv_driver.c`
Purpose: chipset-detection and board-setup helper layer for the RIVA driver. It determines display-head selection, RAM size, max pixel clock, MMIO sub-block pointers, and final `RIVA_HW_INST` configuration.

Important symbols/configuration:
- `riva_is_connected()`: probes PRAMDAC registers to detect output presence.
- `riva_is_second()` / `riva_override_CRTC()`: choose primary vs secondary CRTC, optionally overridden by module parameter.
- `riva_get_memlen()` and `riva_get_maxdclk()`: architecture/chipset-specific capability queries.
- `riva_common_setup()`: populates `RIVA_HW_INST` register bases and finishes display-head/flat-panel decisions before calling `RivaGetConfig()`.

Dependencies:
- `nv_type.h` chipset constants.
- `rivafb.h` private per-device state.
- `nvreg.h` and `riva_hw.h` register/MMIO macros and hardware instance layout.
- PCI config-space reads, including host-bridge lookups for integrated/nForce variants.

Integration role:
- Called from `rivafb_probe()` before framebuffer registration.
- Converts PCI identity plus a mapped control BAR into a fully initialized `RIVA_HW_INST` that `fbdev.c` and `riva_hw.c` can use.

Risks:
- Hardcoded chipset whitelists drive laptop/flat-panel and dual-head behavior; this is brittle and visibly stale.
- `pci_get_domain_bus_and_slot()` results are used without NULL checks before `pci_read_config_dword()`.
- Output detection is register-poke based and timing-sensitive (`mdelay(1)`), so failure modes can be hardware-specific and silent.

Study notes:
- This file is the policy bridge between generic PCI enumeration and the architecture-neutral routines in `riva_hw.c`.
- The `SecondCRTC` decision materially affects which register windows `PCIO/PCRTC/PRAMDAC/PDIO` point at.

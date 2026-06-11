# Research: sources/bpf-next/drivers/video/fbdev/Kconfig

Source group: `group-003477-08a84b3bdfd6`
Grouped report: `Docs/researches/groups/group-003477-08a84b3bdfd6_research.md`

## `sources/bpf-next/drivers/video/fbdev/Kconfig`
Purpose: top-level `fbdev` Kconfig menu for legacy framebuffer drivers. `menuconfig FB` enables the subsystem, selects `FB_CORE` and `FB_NOTIFY`, and exposes a very large catalog of platform-, bus-, and chipset-specific drivers plus helper features.

Important symbols/configuration:
- Core gate: `FB` is the root tristate; most drivers depend on it, many require `FB = y` to avoid module/runtime issues on tightly coupled firmware or platform hardware.
- Helper/feature toggles: repeated `select` usage wires in `FB_IOMEM_HELPERS`, `FB_IOMEM_FOPS`, `FB_MODE_HELPERS`, `VIDEOMODE_HELPERS`, `FB_SYSMEM_HELPERS[_DEFERRED]`, `FB_DDC`, `FB_BACKLIGHT`, `APERTURE_HELPERS`, `VGASTATE`, etc.
- Architecture scoping is explicit: many drivers are only offered on `SPARC`, `PPC`, `ARM`, `MIPS`, `PARISC`, `X86`, `AMIGA`, `ATARI`, `TC`, `PCI`, `USB`, `OF`, or `COMPILE_TEST`.
- Submenus and inclusions: `source "drivers/video/fbdev/geode/Kconfig"`, `omap`, `omap2`, `mmp`, and `core/Kconfig` split the tree into subdomains.

Dependencies:
- Encodes compile-time relationships to subsystems like `PCI`, `USB`, `I2C`, `BACKLIGHT_CLASS_DEVICE`, `LCD_CLASS_DEVICE`, `OF`, `EFI`, `SYSFB`, `CONNECTOR`, and architecture feature flags.
- Some options gate optional companion functionality, e.g. `FB_MATROX_I2C` for monitor/DDC and second-head support, `FB_NVIDIA_I2C`, `FB_RADEON_BACKLIGHT`, `FB_3DFX_ACCEL`.

Integration role:
- This file is the build-time contract for the whole `drivers/video/fbdev` subtree. It determines which objects/directories in the Makefile participate in the build and which helper libraries are pulled in transitively.
- It also documents intended usage and constraints for old hardware paths that are otherwise hard to discover in code.

Risks:
- Heavy use of `select` can hide transitive requirements and make minimal configurations harder to reason about.
- Several entries are legacy or hardware-specific enough that invalid combinations are mostly prevented only by Kconfig dependencies, not by runtime detection.
- Some options expose deprecated or dangerous behavior, e.g. `FB_VIA_DIRECT_PROCFS`.

Study notes:
- Read Kconfig alongside the Makefile: every `CONFIG_FB_*` here maps directly to an object or subdirectory there.
- The file clearly separates true legacy fbdev drivers from firmware/simple framebuffer fallbacks like `FB_VESA`, `FB_EFI`, and `FB_SIMPLE`.

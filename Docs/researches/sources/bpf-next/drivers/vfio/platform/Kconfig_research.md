# Research: sources/bpf-next/drivers/vfio/platform/Kconfig

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/Kconfig`
Purpose: top-level build configuration for VFIO platform-device support, gated to `ARM || ARM64 || COMPILE_TEST`. Important options are `VFIO_PLATFORM_BASE` (shared code + `VFIO_VIRQFD`), `VFIO_PLATFORM` (generic platform bus binder), and deprecated `VFIO_AMBA`; reset helpers are split into a subordinate menu. Integration role is purely configurational: it decides whether common platform VFIO code and reset modules are compiled. Study note: the reset submenu depends only on `VFIO_PLATFORM_BASE`, but individual reset options are further constrained in `reset/Kconfig`.

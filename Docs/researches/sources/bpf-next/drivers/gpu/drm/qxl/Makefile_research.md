# Research: sources/bpf-next/drivers/gpu/drm/qxl/Makefile

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/Makefile`
- Build manifest for the QXL driver object.
- `qxl-y` links the driver from command/ring, KMS, TTM, GEM, ioctl, PRIME, IRQ, release, and debugfs pieces into `qxl.o`.
- Integration role: shows subsystem split: `qxl_kms.c` for hardware init, `qxl_display.c` for modeset, `qxl_release.c` for fence/release handling, and `qxl_ttm.c` for memory management.
- Study note: `qxl_release.o` is part of the build even though many release-path helpers are consumed across nearly every other source file.

# Research: sources/bpf-next/drivers/Makefile

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/Makefile`
- Purpose: top-level build orchestration for the `drivers/` subtree.
- Important symbols/configuration: extensive `obj-y` / `obj-$(CONFIG_...)` directory lists plus ordering comments, e.g. GPIO after pinctrl, regulators/reset early, tty before char, iommu before gpu.
- Dependencies/integration: maps Kconfig symbols to subdirectory inclusion in the kernel build. `obj-$(CONFIG_DRM_ACCEL) += accel/` is the hook that activates the compute-accel subtree.
- Risks: build-order comments are there for real dependency reasons even when Kbuild itself is not a full dependency solver. Wrong ordering can create init-time or link-time regressions.
- Study notes: this file exposes how broad driver families are conditionally compiled versus always descended into (`obj-y`), which is useful when tracing why a subtree builds at all.

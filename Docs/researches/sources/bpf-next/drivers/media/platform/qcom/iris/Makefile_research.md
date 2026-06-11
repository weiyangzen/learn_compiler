# Research: sources/bpf-next/drivers/media/platform/qcom/iris/Makefile

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/Makefile`
Purpose: Build manifest for the `qcom-iris` driver objects.

Important symbols/configuration:
- `qcom-iris-objs` enumerates the compilation units contributing to `qcom-iris.o`.
- Gen1 platform support is conditional: `iris_platform_gen1.o` is included only when `CONFIG_VIDEO_QCOM_VENUS` is unset.
- `obj-$(CONFIG_VIDEO_QCOM_IRIS) += qcom-iris.o` ties object aggregation to the Kconfig symbol.

Dependencies:
- The source list shows subsystems for buffers, HFI protocol generations, platform generations, power/resources/state, vdec/venc, and VPU variants.

Integration role:
- Encodes the driver’s object graph and a noteworthy build-time relationship with the Venus driver config.

Risks:
- The conditional exclusion of `iris_platform_gen1.o` implies overlap or conflict with Venus support; build behavior changes based on unrelated media-driver configuration.
- Object ordering is conventional but large; missing files or wrong conditional logic would surface as unresolved symbols during link.

Study notes:
- Use this file as the entry map when navigating Iris implementation files; it exposes major architectural slices without needing source.

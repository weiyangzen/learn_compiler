# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_probe.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_probe.c`
Owns driver probe/remove, resource acquisition, V4L2 device registration, runtime/system PM hooks, and DT-to-platform-data binding. Important flow: allocate `iris_core`, map registers/IRQ, fetch `iris_platform_data`, install HFI ops, init ICC/domains/clocks/resets, register decoder and encoder video nodes, set DMA mask, and enable autosuspended runtime PM. Integration role is top-level orchestration; study notes are that SoC specialization is almost entirely delegated to platform data, and a likely bug exists in `iris_remove()` calling `video_unregister_device(core->vdev_enc)` even if encoder registration failed during probe cleanup paths.

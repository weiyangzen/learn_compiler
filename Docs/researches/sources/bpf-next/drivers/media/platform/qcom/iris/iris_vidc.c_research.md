# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vidc.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vidc.c`
Provides the V4L2 mem2mem front-end: open/close, queue initialization, ioctl dispatch, session bookkeeping, and assembly of file operations / VB2 ops / ioctl ops into the core object. Important flow includes `iris_open()` doing runtime PM + `iris_core_init()`, allocating an instance through platform `get_instance()`, initializing mem2mem queues, then calling `iris_vdec_inst_init()` or `iris_venc_inst_init()` before linking the session. Integration role is central user-kernel API glue; study risks include `iris_add_session()` silently not adding when max sessions is reached while `open()` still succeeds, decoder-oriented internal-buffer leak checks used for both domains, and the empty `device_run()` meaning actual scheduling is firmware-driven rather than mem2mem-driven.

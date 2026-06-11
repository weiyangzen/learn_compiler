# Research: sources/bpf-next/drivers/media/platform/qcom/iris/Kconfig

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/Kconfig`
Purpose: Kconfig entry for the Qualcomm Iris V4L2 decoder driver.

Important symbols/configuration:
- Defines `CONFIG_VIDEO_QCOM_IRIS` as `tristate`.
- Depends on `VIDEO_DEV` and `ARCH_QCOM || COMPILE_TEST`.
- Selects `V4L2_MEM2MEM_DEV`, `QCOM_MDT_LOADER`, `QCOM_SCM`, and `VIDEOBUF2_DMA_CONTIG`.

Dependencies:
- The selected symbols show Iris depends on V4L2 mem2mem infrastructure, Qualcomm firmware loading, secure monitor calls, and contiguous vb2 DMA buffers.

Integration role:
- Build-time feature gate for the `qcom-iris` module.

Risks:
- `select` forces low-level dependencies on; integration issues can surface at link/runtime rather than config resolution if platform support is incomplete.

Study notes:
- This is decoder-focused despite the nearby CAMSS capture stack; it is a separate media driver path.

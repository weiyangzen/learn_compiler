# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-common.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-common.c`
- Central IPUv3 core driver: SoC type tables, probe/remove, submodule init/teardown, irq-domain setup, child device creation, and many exported helpers for colorspace, rotation, module gating, IDMAC buffer/channel control, and FSU channel linking.
- Important symbols include `ipu_drm_fourcc_to_colorspace()`, `ipu_pixelformat_to_colorspace()`, `ipu_degrees_to_rot_mode()`, `ipu_idmac_*()` buffer/channel helpers, `ipu_module_enable()/disable()`, `ipu_fsu_link()/unlink()`, and `ipu_submodules_init()`. `client_reg[]` maps DT graph port order to spawned child devices.
- Dependencies span most files in this directory plus DRM fourcc, V4L2 pixel formats, DT graph APIs, and generic IRQ chips. Risks/study notes: many register operations encode undocumented hardware behavior (`IPU_CHA_CUR_BUF`, write-one-to-clear paths); initialization order is strict with unwind labels; global client IDs and DT port order make integration topology-sensitive.

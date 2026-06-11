# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_drv.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_drv.c`
- Purpose: top-level parent platform driver that registers the V4L2/media device, encoder/decoder functions, debugfs root, and spawns child core devices.
- Important symbols/config: `vpu_dev_get/put`, encoder/decoder ref helpers, `vpu_probe`/`vpu_remove`, SoC resource tables `imx8qxp_res` and `imx8qm_res`, module param `debug`.
- Dependencies/integration: ties SoC setup/reset callbacks (`vpu_imx8q_*`) to the generic device, then delegates core probing via `of_platform_populate`.
- Risks/study notes: function registration order matters for cleanup paths; debugfs root is global under `amphion_vpu`; runtime PM is enabled on the parent independently from child core PM.

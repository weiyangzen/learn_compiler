# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-4-1.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-4-1.c`
- Purpose: gen1 VFE v4.1 backend with a large helper surface for CAMIF, bus crossbar, write masters, crop/scale/clamp/demux, QoS/VBIF, IRQ control, and RDI/PIX routing.
- Important symbols: `vfe_ops_gen1_4_1` is the per-generation helper table used by the generic gen1 engine; `vfe_ops_4_1` exports the top-level HW ops; helpers such as `vfe_bus_connect_wm_to_rdi()`, `vfe_set_camif_cfg()`, `vfe_set_scale_cfg()`, and `vfe_set_crop_cfg()` do most hardware programming.
- Dependencies/integration: depends on `camss-vfe-gen1.h` generic flow and `camss-vfe-vbif.h` for optional VBIF tuning; `vfe_subdev_init()` wires this backend into common gen1 ISR/video ops.
- Risks/study notes: `vfe_get_ub_size()` returns nonzero only for `vfe_id == 0`, so the visible code assumes a single useful UB layout; `vfe_set_realign_cfg()` is intentionally empty; several output calculations are format-specific and tightly coupled to YUV assumptions, so format expansion here is invasive.

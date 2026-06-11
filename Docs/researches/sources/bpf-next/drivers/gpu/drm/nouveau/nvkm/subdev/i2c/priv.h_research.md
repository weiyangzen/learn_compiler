# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/priv.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/priv.h`
- Purpose: private I2C subdevice definitions and frontend function table.
- Important symbols/config: `struct nvkm_i2c_func`, `nvkm_i2c_new_()`, and extern declarations for AUX interrupt helpers.
- Dependencies: public `subdev/i2c.h`.
- Integration role: ties generation frontends to the generic I2C core with callbacks for pad creation, AUX interrupt handling, and auto-DPCD control.
- Risks: `aux` is documented as “number of native dp aux channels present”; mismatches affect mask calculations in `base.c`.
- Study notes: this header cleanly separates frontend chip policy from shared implementation.

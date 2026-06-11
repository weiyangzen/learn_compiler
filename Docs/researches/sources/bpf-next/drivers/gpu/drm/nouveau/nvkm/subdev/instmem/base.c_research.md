# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/base.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/base.c`
- Purpose: generic instmem object/subdevice implementation: save/restore of preserved objects, allocation wrapping, read/write indirection, and subdevice lifecycle.
- Important symbols/config: `nvkm_instobj_save()/load()`, `nvkm_instobj_new()/wrap()`, `nvkm_instmem_boot()`, subdev `oneinit/init/fini/dtor`, and BAR2 init on first init.
- Dependencies: instmem private API, memory API, BAR subdev.
- Integration role: common base used by all instance-memory backends, including suspend/resume preservation.
- Risks: suspend buffer allocation is size-based and can fail late; zeroing path falls back to word writes if no CPU mapping exists; preserved-object handling depends on backend support.
- Study notes: bootstrapped objects are moved from `list` to `boot` so suspend/resume can treat them specially.

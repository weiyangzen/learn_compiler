# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gddr3.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gddr3.c`
**Purpose:** Helper for translating BIOS timing fields into GDDR3 mode-register values. **Key symbols/config:** Translation tables `ramgddr3_cl_lo/hi` and `ramgddr3_wr_lo`; `nvkm_gddr3_calc()` derives `CL/CWL/WR/DLL/ODT/RON` from BIOS versions `0x10` or `0x20` and rewrites `ram->mr[0..1]`. **Dependencies/integration:** Called by RAM reclocking code after BIOS parsing fills `ram->next->bios` and existing MR state. **Risks/study notes:** Unsupported timing encodings return `-EINVAL/-ENOSYS`; comments note incomplete vendor documentation and possible ambiguity in overlap cases.

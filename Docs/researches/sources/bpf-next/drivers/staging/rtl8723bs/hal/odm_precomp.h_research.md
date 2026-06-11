# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_precomp.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_precomp.h`
Precompiled-style umbrella header for ODM compilation units. It includes `odm_types.h`, all ODM submodule headers, RF/PHY chip headers, generated hardware-image headers, and register/config helpers. Integration role: single translation-unit dependency root for the ODM implementation files. Study note: most ODM C files rely on this rather than explicit narrow includes, so dependency boundaries are intentionally loose.

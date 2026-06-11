# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bios.h

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bios.h`
- Purpose: public interface and core data model for Nouveau’s legacy BIOS parsing layer.
- Important symbols/config: `ROM16`, `ROM32`, `ROMPTR` helpers; `struct bit_entry`, `struct dcb_table`, `enum nouveau_or`, `enum LVDS_script`, and especially `struct nvbios`, which stores parsed script pointers, TMDS/LVDS/panel state, DCB entries, and legacy BMP data.
- Dependencies/integration: includes NVKM subdevice BIOS/DCB/connector headers; used by BIOS parsing, connector detection, and display setup code.
- Risks/study notes: `struct nvbios` mixes persistent parsed data with runtime state like `execute`, `last_script_invoc`, and `lvds_init_run`; consumers must know which fields are valid only after successful parse/init.

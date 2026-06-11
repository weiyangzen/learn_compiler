# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/Kbuild

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/Kbuild`
- Purpose: Build list for pre-NV50 display support within Nouveau.
- Important symbols/config: Adds `arb.o`, `crtc.o`, `cursor.o`, `dac.o`, `dfp.o`, `disp.o`, `hw.o`, encoder/overlay/TV support, and includes `dispnv04/i2c/Kbuild`.
- Dependencies/integration: This file is the local integration point for the NV04 display code studied below.
- Risks/study notes: Confirms the examined files are only part of a broader legacy display stack; missing sibling files may define helpers/types referenced here.

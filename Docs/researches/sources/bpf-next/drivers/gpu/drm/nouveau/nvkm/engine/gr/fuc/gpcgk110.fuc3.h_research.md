# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk110.fuc3.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk110.fuc3.h`
- Purpose: embeds GK110 GPC firmware, keeping the same overall control model while changing several condition constants and wait paths.
- Important symbols/config: data layout still includes `unk_count`/`unk_mask`; code labels match earlier generations, but routines such as `wait_donez`, `wait_doneo`, `mmctx_xfer`, `strand_ctx_init`, `init`, `main`, and `ctx_xfer` use different immediate values (`0x37`/`0x30`-style checks in comments/raw words).
- Dependencies: same fuc3 loader path and the same strict coupling between commented offsets and runtime data memory.
- Integration role: Kepler GK110-specific per-GPC context engine, likely reflecting changed status bits or wider fields in the hardware protocol.
- Risks and study notes: the file is close enough to prior blobs to tempt copy-forward edits, but the small constant changes are exactly the kind that break bring-up; diff it against `gpcgk104.fuc3.h` label-by-label instead of word-by-word.

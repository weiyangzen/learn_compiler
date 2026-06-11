# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv-vbi.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-vbi.c`
- Purpose: VBI capture queue implementation and VBI format negotiation/reset logic.
- Important symbols/config: module params `vbibufs`, `vbi_debug`; vb2 ops `bttv_vbi_qops`; format helpers `bttv_try_fmt_vbi_cap`, `bttv_s_fmt_vbi_cap`, `bttv_g_fmt_vbi_cap`, `bttv_vbi_fmt_reset`; `VBI_OFFSET`, `VBI_BPL`, `VBI_DEFLINES`.
- Dependencies: V4L2 VBI API, resource/crop tracking in `struct bttv`, and VBI RISC builder `bttv_buffer_risc_vbi`.
- Integration role: the main driver wires these ops into the VBI video node, and uses `btv->vbi_fmt.end` / `crop_start` to prevent video/VBI scanline overlap.
- Risks: compatibility behavior intentionally pretends video/VBI windows may overlap even though hardware aborts VBI at video start. That means negotiated formats can overpromise captured lines. Resource interaction with crop is subtle and central.
- Study notes: the key invariant is encoded in `try_fmt`: VBI must start before video capture, but public API behavior preserves older looser semantics. Read alongside `check_alloc_btres_lock` and `disclaim_*_lines`.

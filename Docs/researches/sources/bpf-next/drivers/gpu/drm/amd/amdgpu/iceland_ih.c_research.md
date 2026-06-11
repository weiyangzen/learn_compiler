# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/iceland_ih.c

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/iceland_ih.c`
- Purpose/integration: VI/Iceland interrupt handler IP block. It allocates and programs IH ring buffers, enables/disables interrupt delivery, decodes 4-DWORD legacy IV entries, handles overflow recovery, and plugs into the AMDGPU IP lifecycle as `iceland_ih_ip_block`.
- Important symbols/config: `iceland_ih_irq_init`; `iceland_ih_get_wptr`; `iceland_ih_decode_iv`; `iceland_ih_set_rptr`; `iceland_ih_funcs`; uses a main 64 KiB ring plus `IH_SW_RING_SIZE` soft ring; IRQ entries are tagged with `AMDGPU_IRQ_CLIENTID_LEGACY`.
- Dependencies: common IH helpers (`amdgpu_ih_ring_init`, `amdgpu_irq_init`, IRQ domains), PCI bus mastering, OSS/BIF register headers, and SRBM status/reset bits.
- Risks/study notes: overflow handling advances `rptr` to `(wptr + 16)`, intentionally dropping overwritten vectors to recover. The decode path assumes 16-byte IV format and extracts `src_id`, `src_data[0]`, `ring_id`, `vmid`, and `pasid` only; any newer interrupt metadata format would need a different decoder.

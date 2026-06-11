# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmmcp77.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmmcp77.c`
- Purpose: MCP77 chooses the older NV50 VMM engine with a 512MiB page block.
- Important symbols: `mcp77_vmm` points at `nv50_vmm_*` handlers and sets `.page_block = 1 << 29`; `mcp77_vmm_new()` uses `nv04_vmm_new_()`.
- Dependencies: NV50 VMM implementation.
- Integration role: chipset-specific constructor only; no custom mapping logic.
- Risks: all behavior is inherited, so this file mainly encodes chipset binding and capability mask choice.

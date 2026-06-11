# Research: sources/bpf-next/drivers/gpu/drm/amd/include/beige_goby_ip_offset.h

Source group: `group-001572-7c242f0605bc`
Grouped report: `Docs/researches/groups/group-001572-7c242f0605bc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/beige_goby_ip_offset.h`
- Purpose: ASIC-specific register base map for Beige Goby. It encodes per-IP-block base addresses split by instance and segment.
- Important symbols/configuration: `MAX_INSTANCE`, `MAX_SEGMENT`, `struct IP_BASE_INSTANCE`, and `struct IP_BASE` define the container shape. Each `static const struct IP_BASE ..._BASE` provides the table form, and the large `...__INSTx_SEGy` macro set provides pre-expanded constants for direct macro use.
- Dependencies/integration role: no visible includes; this is pure address data. AMD register code can use it to compute block-relative MMIO addresses for IPs such as `GC`, `UMC`, `MMHUB`, `NBIO`, `DCN`, `VCN0`, etc.
- Risks: the file duplicates the same facts twice, once as structs and once as macros, so divergence would be costly. Many entries are zero-filled placeholders; callers must know whether zero means “unused” or “real base 0”. Several blocks share identical bases (`GC_BASE`/`SDMA0_BASE`, `NBIO_BASE`/`PCIE0_BASE`, `DCN_BASE`/`DPCS_BASE`), so semantic meaning comes from the block name, not the number alone.
- Study notes: this is reference data, not logic. Focus on who consumes `IP_BASE` versus the `__INSTx_SEGy` macros, and on what each “segment” index means in surrounding register-generation code.

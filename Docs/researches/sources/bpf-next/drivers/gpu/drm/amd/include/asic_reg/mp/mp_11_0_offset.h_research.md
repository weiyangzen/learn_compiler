# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_offset.h

Source group: `group-001501-c6cdbefdc176`
Grouped report: `Docs/researches/groups/group-001501-c6cdbefdc176_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_offset.h`
- Purpose: broader MP 11.0.x offset map, including SMN-decoded MP0/MP1 registers and a small MP1 MMU-decoded PM register block.
- Important symbols: MP0/MP1 mailbox ranges still span `C2PMSG_32`-`103`; this file adds `mmMP{0,1}_SMN_ACTIVE_FCN_ID` at `0x00c0`/`0x02c0`, `mmMP1_SMN_PUB_CTRL` at `0x02c5`, `mmMP1_SMN_EXT_SCRATCH0`-`7` at `0x03c0`-`0x03c7`, and absolute SMN addresses `smnMP1_PMI_3_START`, `smnMP1_PMI_3_FIFO`, `smnMP1_PMI_3`.
- Dependencies: expects a matching mask header for field definitions; mixed `mm` and `smn` prefixes imply different access conventions in surrounding code.
- Integration role: centralizes register locations for MP 11 mailbox traffic, interrupt control, virtualization/function selection, public control, scratch exchange, and MP1 PM/MMU interface access.
- Risks and study notes: the include guard is `_mp_11_0_2_OFFSET_HEADER`, not a name derived from the filename, which is a maintainability hazard when multiple 11.0.x variants coexist; the final MMU block uses full SMN addresses rather than the low offset scheme used earlier, so callers must not treat all constants in this header as the same address space.

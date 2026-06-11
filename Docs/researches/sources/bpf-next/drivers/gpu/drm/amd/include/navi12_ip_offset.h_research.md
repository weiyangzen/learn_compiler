# Research: sources/bpf-next/drivers/gpu/drm/amd/include/navi12_ip_offset.h

Source group: `group-001575-94d7a1a39f9d`
Grouped report: `Docs/researches/groups/group-001575-94d7a1a39f9d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/navi12_ip_offset.h`
- Purpose: Navi12 register-base/segment inventory, again exposing both a structured table form and a flattened macro form for compile-time consumers.
- Important symbols/configuration: `MAX_INSTANCE` is `7` and `MAX_SEGMENT` is `5`, reflecting a different indexing scheme from Navi10. More IP blocks are represented here, including `DIO_BASE`, `DMU_BASE`, `DPCS_BASE`, `HDA_BASE`, `NBIF0_BASE`, `PCIE0_BASE`, `SDMA_BASE`, `USB0_BASE`, and `UVD0_BASE`.
- Dependencies: same minimal dependency surface as the other offset headers: `unsigned int`, `__maybe_unused`, and preprocessor consumers. The data shape strongly suggests code generation from hardware IP descriptions.
- Integration role: this header supplies per-block base offsets for a richer discrete-GPU topology than Navi10. Some blocks have multiple populated instances or multiple bus-address domains, e.g. `CLK_BASE` spreads distinct clock register ranges across instances `0` through `5`, and `UMC_BASE` uses four populated instances.
- Risks: there are duplicated or near-duplicated mappings that require careful consumer semantics. `DMU_BASE` and `DPCS_BASE` are identical in this file, and `SDMA_BASE` instance `0` and `1` are identical, so software must know whether those represent aliases or truly separate engines.
- Study notes: this file mixes low MMIO-style offsets (`0x000...`) with large apertures (`0x024...`, `0x044...`, `0x05B...`), which hints at multiple address spaces or bridge domains. `MP1_BASE` is especially worth noting because its struct initializer starts with `0x00016000`, but the flattened macro section defines `MP1_BASE__INST0_SEG0` as `0x00016200`; that mismatch is a concrete review risk inside the header itself.

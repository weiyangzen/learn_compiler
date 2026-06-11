# Research: sources/bpf-next/drivers/gpu/drm/amd/include/soc15_ih_clientid.h

Source group: `group-001576-7c946c918e15`
Grouped report: `Docs/researches/groups/group-001576-7c946c918e15_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc15_ih_clientid.h`
- Purpose: Defines interrupt-handler client IDs for SOC15 and SOC21 GPU families, plus exported name mapping for SOC15 client IDs.
- Important symbols/configuration: `enum soc15_ih_clientid` assigns client slots `0x00` through `0x1f`, ending with `SOC15_IH_CLIENTID_MAX`; aliases map renamed or repurposed clients such as `SOC15_IH_CLIENTID_VCN = ...UVD`, `VCN1 = ...UVD1`, `VMC1 = ...PCIE0`, and several `SDMA*` aliases including a Sienna Cichlid-specific `SOC15_IH_CLIENTID_SDMA3_Sienna_Cichlid = SOC15_IH_CLIENTID_ISP`. `extern const char *soc15_ih_clientid_name[];` declares a parallel name table that must stay in sync. `enum soc21_ih_clientid` provides a newer, smaller client map with its own `..._MAX`.
- Dependencies: Header-only enums plus one external array declaration. The comment explicitly documents a dependency between the enum ordering and `soc15_ih_clientid_name`.
- Integration role: Centralizes decoding of interrupt source client IDs emitted by hardware. Driver interrupt paths can compare raw IDs to these enums and, for SOC15, map them to readable names.
- Risks: The alias-heavy design preserves compatibility but makes symbolic meaning generation-specific. The explicit comment about updating `soc15_ih_clientid_name` indicates a maintenance hazard: changing enum order or inserting values can silently break name decoding. SOC15 and SOC21 IDs should not be mixed; same numeric slot can mean different clients across generations.
- Study notes: Separate “canonical numeric slots” from “semantic aliases.” For debugging, the alias lines are the high-value part because they show how later hardware/functions are projected onto earlier interrupt ID layouts.

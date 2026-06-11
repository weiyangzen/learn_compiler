# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-lga-regs.h

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-lga-regs.h`
- Purpose: macro/register definition header for the original Cadence LGA register layout.
- Important contents: LM/RP/AT register bases, BAR config encodings, endpoint function config-space offsets, outbound/inbound translation fields, LTSSM delay bits, and normal-message encoding.
- Dependencies/integration: this is the register ABI for `pcie-cadence.c`, `pcie-cadence-host.c`, and `pcie-cadence-ep.c`.
- Risks/study notes: several macros encode hardware semantics directly, e.g. mandatory hardcoded RID bit in RC mode and aperture encodings adjusted by `-2` or similar shifts. Comparing with the HPA header is useful because the two generations are not interchangeable.

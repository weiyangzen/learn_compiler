# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_pif_regs.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_pif_regs.h`
- Auto-generated address map for the `PMMU_PIF` block, which appears to be the PMMU-facing interconnect/port interface rather than translation state itself.
- Important registers cover credit thresholds, separation/credit-disabling, rate limiter controls, arbitration, clock gating, SPI/SEI interrupt cause/mask/clear registers, debug buffer counters/full flags, E2E routing config, and base/mask windows for PMMU/PCI/TPC/DEC targets plus corresponding debug regions.
- Integration role is interconnect flow-control and routing configuration around the PMMU. There is no mask file in this prompt, so either whole-register writes or masks from elsewhere are expected. Risk notes: the PCI base/mask naming order is not perfectly intuitive (`PCI0`, `PCI2`, `ADDR_MASK_PCI1`, `BASE_ADDR_PCI1`, `ADDR_MASK_PCI2`), so consumers must not assume sequential naming semantics.

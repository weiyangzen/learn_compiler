# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_regs.h`
Purpose: full MMIO address map for the MME queue manager.  
Important symbols/configuration: covers global config/error state, PQ/CQ rings, command processor state, fences/barriers, PQ cache (`PQC`), arbitration weights/credits, ARC CQ plumbing, address overrides, engine base addresses, perf counters, indirect APB gateway, rate-limit config, and SEI status.  
Dependencies/integration/risk/study notes: this is the central queueing/scheduling interface for feeding MME work. It integrates with ARC auxiliary/duplicate/AXUSER/CGM sub-blocks and likely with firmware and host driver ring management; risk is very high because register group boundaries are large and many counters/pointers must stay coherent.

# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_regs.h`
- Purpose: primary register map for the TPC0 queue manager (`QMAN`) block.
- Important symbols: global config/error space, producer/completion queues (`PQ_*`, `CQ_*`), command processor state/fences/barriers, PQC staging, arbitration weights/credits, ARC CQ integration, address-base overrides, rate limiting, indirect APB gateway, SEI/error status, and perf counters.
- Dependencies/integration: central control plane for enqueueing work, tracking completions, feeding the ARC/QM firmware path, and arbitrating memory traffic; related files provide AXUSER, CGM, and ARC auxiliary sub-blocks.
- Risks/study notes: this file mixes many logical subsystems under one aperture; indexed queues and split 64-bit addresses dominate correctness risk; command-processor and arbitration registers likely have strong sequencing requirements.

# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pfvf.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pfvf.c`
Purpose: implements Gen4 PF/VF messaging with separate PF2VM and VM2PF CSRs and simpler ACK semantics than Gen2. Important symbols: Gen4 CSR format shifts/masks, interrupt source/mask helpers, `adf_gen4_pfvf_send()`, `adf_gen4_pfvf_recv()`, and `adf_gen4_init_pf_pfvf_ops()`. Dependencies: shared pfvf encoders/decoders, PMISC offsets from `adf_gen4_hw_data.h`, mutexes, and poll helpers. Integration role: supplies PF-side SR-IOV communication ops for Gen4 devices. Risks/study notes: unlike Gen2 there is no in-use collision protocol here, so correctness relies on exclusive higher-level use of each CSR and the external lock.

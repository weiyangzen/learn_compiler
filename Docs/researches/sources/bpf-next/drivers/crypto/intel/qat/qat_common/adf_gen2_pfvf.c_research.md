# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_pfvf.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_pfvf.c`
Purpose: implements Gen2 PF/VF messaging over shared CSR halves, including send/receive, interrupt masking, collision handling, and protocol compatibility behavior. Important symbols: `pfvf_gen2_params`, `adf_gen2_pfvf_send()`, `adf_gen2_pfvf_recv()`, `gen2_csr_*` helpers, and exported `adf_gen2_init_pf_pfvf_ops()/adf_gen2_init_vf_pfvf_ops()`. Dependencies: pfvf message encoders/decoders, mutexes, `read_poll_timeout`, PMISC CSR access, and compatibility/version constants. Integration role: supplies generation-specific mailbox semantics to shared SR-IOV communication code. Risks/study notes: in-use patterns and notification special-casing are subtle; race mitigation for pending VF2PF interrupts is explicitly hardware-workaround driven; legacy non-system messages are ignored by design.

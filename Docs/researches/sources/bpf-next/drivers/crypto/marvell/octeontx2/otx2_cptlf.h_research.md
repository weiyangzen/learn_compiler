# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptlf.h

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptlf.h`
Purpose: shared LF definitions and hot-path inline helpers. It contains queue sizing constants, LF/LFS state structs, hardware-ops abstraction, queue allocation, MMIO register programming, queue enable/disable logic, and instruction submission via LMTST.

Important symbols/configuration: queue sizing macros (`OTX2_CPT_INST_QLEN_*`), `struct otx2_cptlf_info`, `struct otx2_cptlfs_info`, `struct cpt_hw_ops`, `otx2_cpt_alloc_instruction_queues()`, `otx2_cptlf_do_disable_iqueue()`, `otx2_cpt_fill_inst()`, and `otx2_cpt_send_cmd()`.

Dependencies: SoC-specific asm/LMT support, mailbox/RVU headers, common CPT types, and request-manager types.

Integration role: this header is the core execution-path toolbox. PF and VF code both rely on it to allocate DMA-coherent instruction rings, program LF CSRs, and submit fully formed `CPT_INST_S` entries to hardware.

Risks: heavy inline MMIO logic makes call sites simple but hides expensive behavior; disable path polls hardware with fixed timeouts and sends LF reset messages inline; queue length macros encode a hardware erratum workaround that downstream users must preserve.

Study notes: understand the distinction between queue enqueue enable (`LF_CTL.ena`) and execution enable (`LF_INPROG.eena`), and how `cpt_hw_ops` lets CN10K-specific completion/result handling swap in without changing callers.

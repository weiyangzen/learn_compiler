# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_hw_types.h

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_hw_types.h`
Purpose: hardware contract header for Marvell OcteonTX2/CN10K CPT blocks. It defines PCI IDs, register offsets, interrupt vector IDs, completion/error enums, and the exact in-memory/register bit layouts for CPT instructions, results, and key CSRs.

Important symbols/configuration: `OTX2_CPT_*`/`CN10K_CPT_*` device IDs, PF/LF/VF register offsets, `OTX2_CPT_INST_SIZE`, MSI-X vector counts, `union otx2_cpt_inst_s`, `union otx2_cpt_res_s`, and register overlay unions such as `otx2_cptx_lf_ctl`, `otx2_cptx_lf_done_wait`, `otx2_cptx_af_lf_ctrl`.

Dependencies: only `<linux/types.h>` plus kernel bit macros assumed by consumers. Most other driver files depend on these constants/unions to do MMIO and to encode/decode DMA-visible descriptors.

Integration role: this is the ABI surface between driver and hardware/firmware. PF, VF, mailbox, queue management, and request submission code all consume these layouts.

Risks: bitfields are architecture/endian sensitive; several comments describe hardware semantics not enforced by code; CN9K vs CN10K result layout differs (`s` vs `cn10k`), so callers must select the right accessor path.

Study notes: track which fields are software-polled (`compcode`, `done`), which are mailbox programmed (`grp`, `pri`, `ctx_ilen`), and which alignments matter (`res_addr`/result buffer, queue base, LMT line).

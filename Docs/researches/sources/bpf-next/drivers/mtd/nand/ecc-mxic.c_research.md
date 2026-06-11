# Research: sources/bpf-next/drivers/mtd/nand/ecc-mxic.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/ecc-mxic.c`
- Purpose: Macronix DPE hardware ECC engine, supporting both external and pipelined integration models.
- Important symbols/config: `struct mxic_ecc_engine` wraps registers, IRQ/completion, and two `nand_ecc_engine` objects (`external_engine`, `pipelined_engine`). `struct mxic_ecc_ctx` tracks per-page geometry, parity/meta sizes, request-tweaking buffers, and status-byte handling. Key hooks are `mxic_ecc_init_ctx_*()`, `mxic_ecc_prepare_io_req_*()`, `mxic_ecc_finish_io_req_*()`, and `mxic_ecc_process_data_pipelined()`. Custom OOB layout ops place metadata before parity.
- Dependencies/integration: registered as an on-host ECC engine, matched via DT `nand-ecc-engine`. Uses DMA SG lists plus request tweaking from `ecc.c`. Pipelined mode is consumed by host controllers that call the exported pipelined helpers.
- Risks: the implementation is tightly coupled to hardware-reported spare layout; init rejects any mismatch between driver-derived per-step OOB geometry and DPE register values. External-mode writes and reads iterate step-by-step under a mutex, so pairing prepare/finish correctly is mandatory.
- Study notes: this driver’s distinctive feature is the inserted per-step status bytes (`STAT_BYTES`) that must be removed/reinserted around normal OOB buffers.

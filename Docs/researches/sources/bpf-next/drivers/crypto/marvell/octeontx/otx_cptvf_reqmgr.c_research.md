# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_reqmgr.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_reqmgr.c`
- Purpose: low-level VF request manager that maps SG buffers, builds CPT instruction payloads, manages pending completion queues, and posts commands to hardware.
- Important symbols: `setup_sgio_list`, `process_request`, `otx_cpt_do_request`, `process_pending_queue`, `otx_cpt_post_process`, `cpt_fill_inst`, `cpt_send_cmd`.
- Dependencies: VF state, request-manager ABI header, hardware instruction/result layouts, Linux DMA mapping and timing primitives.
- Integration role: this is the submit/completion datapath between algorithm code and the VF MMIO queue.
- Risks: visible cleanup bug in `setup_sgio_components()` unmaps using `list[i]` inside a `for (j ...)` rollback loop, which likely unmaps the wrong DMA addresses after partial failure; pending queue backpressure uses callback-side `-EBUSY`/`-EINPROGRESS` signaling and is easy to misuse; completion timeout handling is polling-driven.
- Study notes: request submission writes an `otx_cpt_inst_s` into the circular command queue and rings the doorbell with one instruction count.

# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_reqmgr.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_reqmgr.c`
Purpose: VF datapath request submission and completion draining. It allocates pending-queue entries, converts `otx2_cpt_req_info` into a hardware instruction, sends it to an LF, and later processes completion codes and invokes callbacks.

Important symbols/configuration: pending-entry timeout thresholds, queue stop/resume margins, command timeout, `process_request()`, `otx2_cpt_do_request()`, completion interpreter `cpt_process_ccode()`, completion-drain loop `process_pending_queue()`, and engine-group accessor `otx2_cpt_get_eng_grp_num()`.

Dependencies: VF state header, common CPT helpers, request-manager structs/helpers, LF ops (`send_cmd`, result decoding).

Integration role: this is the core asynchronous execution engine behind all VF crypto algorithms. `otx2_cptvf_algs.c` constructs requests; this file manages queue admission, DMA/result ownership, submission ordering, and callback completion.

Risks: correctness depends on pending queue order matching hardware queue order; `-EBUSY` is overloaded as a sender-throttling signal; timeout handling for `NOTDONE` can extend a request’s lifetime multiple times; callback execution occurs outside the spinlock but with info ownership transfer semantics that callers must respect.

Study notes: follow the lifecycle of `struct otx2_cpt_inst_info`: created by SG helpers, attached to a pending entry, filled into `CPT_INST_S`, completed by interrupt-driven `otx2_cpt_post_process()`, then freed in the algorithm callbacks.

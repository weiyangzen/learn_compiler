# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_reqmanager.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_reqmanager.c`
- Purpose: VF request submission/completion engine. It maps buffers, builds SG IO lists, allocates pending slots, emits `cpt_inst_s` commands, and reaps completions.
- Important symbols/config: `setup_sgio_components`, `setup_sgio_list`, `send_cpt_command`, `process_pending_queue`, `process_request`, `vq_post_process`, and `cptvf_do_request`.
- Dependencies/integration/risk: depends on `request_manager.h`, the VF queue model, and `cpt_hw_types.h`. Visible bugs/risks: the SG cleanup loop unmaps `list[i]` instead of `list[j]`, completion processing frees request state before invoking the callback path that depends on copied status, and queue advancement/backpressure logic is tuned for one queue and one pending ring shape.

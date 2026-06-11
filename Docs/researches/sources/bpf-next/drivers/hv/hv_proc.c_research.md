# Research: sources/bpf-next/drivers/hv/hv_proc.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_proc.c`
- Purpose: Hyper-V processor/partition management helpers for depositing memory, adding logical processors, creating VPs, notifying partition events, and probing LP existence through hypercalls.
- Key symbols/config: `HV_DEPOSIT_MAX`; `hv_call_deposit_pages()`, `hv_deposit_memory_node()`, `hv_result_needs_memory()`, `hv_call_add_logical_proc()`, `hv_call_create_vp()`, `hv_call_notify_all_processors_started()`, `hv_lp_exists()`.
- Dependencies/integration/risk/study notes: depends on `hyperv_pcpu_input_arg/output_arg`, page allocation/splitting, and Hyper-V status decoding from `hv_common.c`; notable risk is retry-on-insufficient-memory behavior that allocates/deposits additional pages, with IRQs disabled around actual hypercalls but not around memory allocation.

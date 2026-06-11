# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_adminq.h

Source group: `group-002485-4cb571f2381f`
Grouped report: `Docs/researches/groups/group-002485-4cb571f2381f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_adminq.h`
- Declares the i40e Admin Queue ring/data structures, descriptor helpers, send-command detail metadata, ARQ event wrapper, and AQ error-to-POSIX conversion.
- Important symbols: `struct i40e_adminq_ring`, `struct i40e_asq_cmd_details`, `struct i40e_arq_event_info`, `struct i40e_adminq_info`, `I40E_ADMINQ_DESC`, `I40E_ADMINQ_DETAILS`, `i40e_aq_rc_to_posix`, `I40E_ASQ_CMD_TIMEOUT`.
- Dependencies: Linux mutexes, DMA/virtual memory helpers from `i40e_alloc.h`, and AQ descriptor definitions from `i40e_adminq_cmd.h`.
- Integration role: shared contract for `i40e_adminq.c` and any caller issuing AQ commands or consuming AQ events.
- Risks: queue/ring fields are assumed by macro indexing and low-level code; misuse of `callback`, `async`, `postpone`, or `wb_desc` in `i40e_asq_cmd_details` can easily create completion-order bugs.
- Study notes: `i40e_aq_rc_to_posix` is a local translation table for FW return codes, useful when tracing how firmware-specific errors surface to kernel callers.

# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_adminq.c

Source group: `group-002485-4cb571f2381f`
Grouped report: `Docs/researches/groups/group-002485-4cb571f2381f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_adminq.c`
- Implements Admin Queue allocation, register programming, initialization/shutdown, send/receive path mechanics, and firmware capability bootstrap for i40e.
- Important symbols: `i40e_init_adminq`, `i40e_shutdown_adminq`, `i40e_asq_send_command_atomic_exec`, `i40e_clean_arq_element`, `i40e_set_hw_caps`, plus the ASQ/ARQ ring alloc/free/config helpers.
- Dependencies: memory allocators from `i40e_alloc.h`, register access macros from `i40e_register.h`, AQ commands/prototypes from `i40e_prototype.h`, and `struct i40e_adminq_info` from `i40e_adminq.h`.
- Integration role: this is the transport layer for firmware/AdminQ communication. Driver startup depends on it to learn FW/API/NVM versions, set capability bits, and later issue AQ commands safely under mutex protection.
- Risks: concurrency and hardware state are tightly coupled. Queue indices, tail updates, and timeout loops must stay exact; async/postponed command rules are validated but still subtle. Error mapping often collapses FW failures to generic `-EIO`.
- Study notes: ASQ completion uses head-pointer progress instead of DD bits; ARQ buffers are pre-posted DMA buffers recycled in place; `i40e_init_adminq` retries firmware-version fetch after resume to handle early-FW readiness races.

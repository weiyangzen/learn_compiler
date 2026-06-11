# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v3.1.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v3.1.c`
- Purpose: IPA core register map for v3.1 hardware, exported as `ipa_regs_v3_1`.
- Important symbols/config: covers global config (`COMP_CFG`, `CLKON_CFG`, `ROUTE`, `SHARED_MEM_SIZE`), queue manager limits, hash flush register, resource-group registers, endpoint init/status registers, combined filter/router hash config (`ENDP_FILTER_ROUTER_HSH_CFG`), and IPA IRQ registers including `IPA_IRQ_UC`.
- Integration: consumed by `ipa_reg()` callers such as table setup, interrupt code, endpoint configuration, and power/clock setup.
- Risks: old endpoint register layout uses 0x70 stride and combined filter/router hash config; later versions split or widen fields. `LOCAL_PKT_PROC_CNTXT` comment notes 8-byte alignment sensitivity.
- Study notes: this file is the baseline for how endpoint programming was originally modeled before later feature expansion.

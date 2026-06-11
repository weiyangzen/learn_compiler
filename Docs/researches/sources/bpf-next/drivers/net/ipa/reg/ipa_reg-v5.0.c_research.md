# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v5.0.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v5.0.c`
- Purpose: major IPA v5.0 register map revision.
- Important symbols/config: `FLAVOR_0` moves to offset 0; global offsets are reworked; route register bit packing changes substantially; hash flush becomes unified cache flush via `FILT_ROUT_CACHE_FLUSH`; endpoint stride increases to `0x80`; combined hash config is replaced by split `ENDP_FILTER_CACHE_CFG` and `ENDP_ROUTER_CACHE_CFG`; timer granularity fields widen; resource-group coverage expands to 0/1, 2/3, 4/5, 6/7.
- Integration: directly matches the `ipa_table.c` v5.0+ branches for filter bitmap handling, unified cache flush, and separate filter/router cache config programming.
- Risks/study note: this is the biggest IPA-side ABI break in the set. Any legacy assumptions about endpoint stride, IRQ offsets, or combined hash masks fail here.

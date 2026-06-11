# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_llh.c

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_llh.c`
Purpose/symbols: Low-level ATL2 register accessors wrapping specific bitfields/registers such as RSS selection, new RPF enable, VLAN/L2 tags, TX scheduling weights/credits, launch-time clock ratio, ART records, and firmware shared-buffer access.
Dependencies/integration: Used by ATL2 core and firmware-support code as the only direct writer/reader for many ATL2-specific registers; built on generic `aq_hw_write_reg`, `aq_hw_write_reg_bit`, and `aq_hw_read_reg`.
Risks/study notes: Shared-buffer helpers are raw transport only and provide no consistency guarantees; `hw_atl2_init_launchtime()` hardcodes FPGA-version thresholds into clock-ratio selection, so version interpretation matters for timing behavior.

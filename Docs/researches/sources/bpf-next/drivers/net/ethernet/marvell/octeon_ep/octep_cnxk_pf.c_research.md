# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_cnxk_pf.c

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_cnxk_pf.c`
- Purpose: CNXK PF backend parallel to `octep_cn9k_pf.c`, adapted to CNXK register layout and reset/queue semantics.
- Important symbols: `octep_device_setup_cnxk_pf()` fills the hardware ops table; `octep_setup_oq_regs_cnxk_pf()` adds CNXK-specific watermark programming and retries if `SLIST_BADDR` does not stick; `octep_soft_reset_cnxk_pf()` performs chip-domain reset.
- Dependencies/integration: uses `octep_regs_cnxk_pf.h`, shared config/macros from `octep_config.h`, and the same NAPI/mailbox/control-plane integration pattern as CN9K.
- Risks: OQ base-address programming can fail with `ULLONG_MAX` or timeout, exposing hardware fragility; this backend enables only one mailbox interrupt bank (`MBOX_RINT(0)`), unlike CN93’s two-bank handling.
- Study notes: structure is intentionally near-isomorphic to CN93 code, so diffs between the two files highlight family-specific ABI: watermark support, reset register choice, interrupt naming, and BAR window constants.

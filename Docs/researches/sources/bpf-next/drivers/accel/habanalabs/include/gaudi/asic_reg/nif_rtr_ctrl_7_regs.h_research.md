# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_7_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_7_regs.h`
Auto-generated MMIO register map for Gaudi `NIF_RTR_CTRL_7`, a router-control block instance. Important symbols group into address-scrambling / polynomial tables (`HBM_POLY_H3_*`, `SRAM_POLY_H3_*`), rate-limit and timeout controls (`RL_*`), end-to-end traffic sizing/counters (`E2E_*`), non-linear mapping selectors/offsets (`NL_*`), security/private address-range windows for AW/AR paths (`RANGE_SEC_*`, `RANGE_PRIV_*`), and latency-governor style fields (`RGL_*`). Dependencies are purely preprocessor-level here, but this header is meant to pair with MMIO access helpers and likely companion mask definitions elsewhere. Integration role is as the authoritative address table for programming one NIF router instance; repeated indexed register families imply loops in caller code. Risks/study notes: very high copy/paste hazard, many low/high and AW/AR pairs, counters vs wraps are easy to confuse, and the `DO NOT EDIT` banner means fixes must happen in the generator/source spec, not here.

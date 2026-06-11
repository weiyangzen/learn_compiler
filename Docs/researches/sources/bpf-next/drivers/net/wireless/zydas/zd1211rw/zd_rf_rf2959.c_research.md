# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_rf2959.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_rf2959.c`
- Purpose: RF2959 backend for older ZD1211 devices.
- Important symbols: `rf2959_table`, `rf2959_init_hw()`, `rf2959_set_channel()`, `rf2959_switch_radio_on()/off()`, `zd_rf_init_rf2959()`.
- Dependencies/integration: plain serial RF writes through generic USB RF-write path; no CR-based fast RF write path here.
- Risks: explicitly rejects ZD1211B; many comments describe uncertain or vendor-derived settings, including “bogus” register references and alternative values.
- Study notes: this backend is simpler than AL/UW variants: init once with a large CR table plus RF register list, then channel changes are just two RF writes.

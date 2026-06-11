# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-dntv-live-dvbt-pro.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dntv-live-dvbt-pro.c`
- Purpose: keymap for the DigitalNow DNTV Live DVB-T Pro remote.
- Important symbols: `dntv_live_dvbt_pro[]`, `dntv_live_dvbt_pro_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_DNTV_LIVE_DVBT_PRO`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: much richer than the non-Pro version, with many STB/media keys; still tagged as legacy/unknown protocol, so the actual decoder choice lives elsewhere.

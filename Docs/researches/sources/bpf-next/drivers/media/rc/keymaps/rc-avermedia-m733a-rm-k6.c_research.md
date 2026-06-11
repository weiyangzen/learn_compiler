# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-m733a-rm-k6.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-m733a-rm-k6.c`
- Purpose: RM-K6-specific keymap for Avermedia M733A.
- Important symbols: `avermedia_m733a_rm_k6[]`, `avermedia_m733a_rm_k6_map`, `RC_PROTO_NEC`, `RC_MAP_AVERMEDIA_M733A_RM_K6`.
- Dependencies/integration: standard RC-core map registration.
- Risks/study notes: entries substantially mirror the RM-K6 subset in `rc-avermedia-m135a.c`; maintenance duplication is the main visible risk.

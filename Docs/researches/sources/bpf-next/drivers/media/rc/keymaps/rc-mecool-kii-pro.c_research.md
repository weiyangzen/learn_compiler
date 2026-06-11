# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-mecool-kii-pro.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-mecool-kii-pro.c`
- Purpose: NEC keymap for the Mecool Kii Pro remote.
- Important symbols: `mecool_kii_pro[]`, `mecool_kii_pro_map`, `RC_PROTO_NEC`, `RC_MAP_MECOOL_KII_PRO`.
- Dependencies/integration: Android/STB-style RC-core map.
- Risks/study notes: includes app/mouse/web/function mappings via generic Linux keys like `KEY_APPSELECT`, `KEY_CONTEXT_MENU`, `KEY_WWW`; userspace interpretation is platform-specific.

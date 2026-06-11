# Research: sources/bpf-next/sound/hda/codecs/senarytech.c

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/senarytech.c`
Standalone HDA codec driver for Senary SN6186-like hardware using the generic HDA parser instead of the Realtek helper stack. Main symbols are `struct senary_spec`, default pin fixup `senary_pincfg_default`, EAPD discovery/control (`senary_auto_parse_eapd()`, `senary_auto_vmaster_hook()`), vendor init sequence `senary_init_verb()`, optional beep auto-detection, and `senary_probe()` which forces a default pin config if no quirk is found for vendor `0x1fa86186`. Integration role is a thin generic-HDA codec with custom vendor verbs, GPIO LED staging, and EAPD master-mute coupling; dependencies are generic HDA parser/build functions and optional beep support. Risks are sparse but important: undocumented vendor verbs on NID `0x1b`, duplicated init during probe and init path, fixed pin-cap override for headset mic, and forced `sync_write`/bus reset policy for resume stability.

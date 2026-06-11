# Research: sources/bpf-next/drivers/hid/hid-ezkey.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-ezkey.c`
- Purpose / integration: quirk driver for a BTC/ezkey keyboard with nonstandard consumer usages implementing mouse button and wheel behavior.
- Important symbols / dependencies: `ez_input_mapping()` remaps consumer usages `0x230`, `0x231`, and `0x232` to `BTN_MOUSE`, `REL_WHEEL`, and a temporary `REL_HWHEEL`; `ez_event()` intercepts that temporary horizontal-wheel event and re-emits it as inverted vertical wheel motion.
- Risks: the translation assumes the device’s bogus wheel usage is never intended to be a real horizontal wheel; only the explicitly listed usages are handled.
- Study notes: the two-phase mapping is deliberate: generic HID mapping gives the event a slot, then the event hook corrects the semantic meaning before it reaches userspace.

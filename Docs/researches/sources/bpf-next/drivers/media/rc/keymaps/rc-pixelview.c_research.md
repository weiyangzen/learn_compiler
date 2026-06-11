# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview.c`
Purpose: legacy Pixelview keymap registered as `RC_MAP_PIXELVIEW`. It mixes tuner/media controls, digits, transport-ish actions, fine-tune keys mapped to keypad plus/minus, and a few legacy application actions like `KEY_SETUP`, `KEY_GOTO`, `KEY_REFRESH`. Integration is purely via rc-core map naming. Risk: comments indicate some button labels invert expected semantics (“chn down/up”, “vol down/up”), so scancode-to-key choice is based on intended UI behavior, not necessarily textual labeling.

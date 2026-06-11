# Research: sources/bpf-next/drivers/hid/hid-creative-sb0540.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-creative-sb0540.c`
- Purpose / integration: custom HID driver for the Creative SB0540 receiver that decodes raw 6-byte IR packets into Linux input key events instead of relying on generic HID key mapping.
- Important symbols / dependencies: `creative_sb0540_key_table` and `creative_sb0540_codes` must stay index-aligned; `reverse()` bit-reverses the on-wire code byte; `creative_sb0540_raw_event()` builds the LIRC-style `main_code`; `input_configured` installs the custom keymap and `input_mapping` returns `-1` to bypass generic HID mapping.
- Risks: unknown or reserved codes are logged as errors on every event, so bad traffic can spam logs; decode logic is hard-coded to `len == 6` and the exact packet format.
- Study notes: the file is small but table-driven; the key thing to verify when changing it is that code-table order and key-table order remain identical.

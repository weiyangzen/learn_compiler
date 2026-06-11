# Research: sources/bpf-next/drivers/hid/hid-lenovo.c

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lenovo.c`
- Purpose: multi-device Lenovo/IBM HID driver covering ThinkPad keyboards, TrackPoint variants, X1/X12 tablet keyboards, ultrabook docks, and ScrollPoint mice. It adds descriptor fixups, custom key mappings, sysfs controls, LED support, and per-device event handling on top of generic HID.
- Important symbols/config: `struct lenovo_drvdata` is the per-device state hub; `lenovo_report_fixup()` patches broken report descriptors by product and byte offset; `lenovo_input_mapping_*()` remap vendor usages to Linux key codes; `lenovo_features_set_*()` and sysfs attrs expose keyboard/TrackPoint settings; `lenovo_led_set_tp10ubkbd()` / `lenovo_led_set_tpkbd()` implement device-specific LED protocols.
- Dependencies: kernel HID/input/LED/sysfs/workqueue APIs plus `hid-ids.h` product IDs. It relies heavily on report IDs, vendor usage pages, and device-specific raw/output/feature reports.
- Integration role: registered as `lenovo_driver`; `probe()` parses/starts HID, then dispatches to per-product setup. `event()`, `raw_event()`, `report_fixup()`, `input_mapping()`, `input_configured()`, `reset_resume()`, and remove paths all cooperate to keep firmware state and Linux input semantics aligned.
- Risks: many magic offsets and descriptor-size checks make fixups brittle across firmware revisions; `hid_get_drvdata()` is temporarily abused as a sentinel `(void *)1` during TPKBD setup; fn-lock state is cached and sometimes forced because hardware state cannot be read; the X12 raw-event path accepts `size >= 3` but reads a 32-bit value from `data`, which is a visible bounds-risk.
- Study notes: follow by device family, not top-to-bottom. The main split is TPKBD vs compact/TrackPoint II vs TP10/X1/X12 tablet keyboards. Pay attention to where state changes are only cached versus actually synchronized to hardware.

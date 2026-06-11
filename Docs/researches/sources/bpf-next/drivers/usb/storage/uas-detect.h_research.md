# Research: sources/bpf-next/drivers/usb/storage/uas-detect.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/uas-detect.h`
- Purpose: inline helper logic deciding whether a mass-storage interface should bind to UAS instead of usb-storage.
- Important symbols: `uas_is_interface()`, `uas_find_uas_alt_setting()`, `uas_find_endpoints()`, `uas_use_uas_driver()`.
- Dependencies: USB descriptors, HCD capabilities, `usb_stor_adjust_quirks()`, and usb-storage quirk flags from `usb.h`.
- Integration role: included by both `usb.c` and `uas.c`; `usb.c` uses it to decline binding when UAS is viable, while `uas.c` uses it during probe.
- Risks: endpoint discovery depends on `USB_DT_PIPE_USAGE` descriptors; malformed descriptors silently disable UAS fallback.
- Risks: ASMedia, Seagate, Realtek/HIKSEMI, controller SG, and streams checks are heuristic and heavily quirk-driven; the file encodes policy, not just detection.
- Study notes: UAS is rejected if scatter-gather is unsupported or if SuperSpeed streams are unavailable, even when descriptors advertise UAS.

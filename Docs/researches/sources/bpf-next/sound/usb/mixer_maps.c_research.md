# Research: sources/bpf-next/sound/usb/mixer_maps.c

Source group: `group-004406-d939e85130d5`
Grouped report: `Docs/researches/groups/group-004406-d939e85130d5_research.md`

## `sources/bpf-next/sound/usb/mixer_maps.c`
- Purpose: static quirk database for USB mixer naming, dB scaling, selector labels, connector-event delegation, and simplified UAC3 BADD profile naming.
- Important symbols: `struct usbmix_dB_map` overrides reported volume dB ranges; `struct usbmix_name_map` can rename a unit/control or disable it entirely by leaving `name == NULL` and `dB == NULL`; `struct usbmix_selector_map` supplies fixed enumerated labels; `struct usbmix_ctl_map` binds all of that to a concrete `USB_ID(...)`. `usbmix_ctl_maps[]` is the main device table; `uac3_badd_usbmix_ctl_maps[]` is the subclass-based BADD table.
- Dependencies: this file is `#include`d directly into `mixer.c`, so it shares that translation unit’s type/macro context, including `USB_ID`, UAC feature constants, BADD constants, and `struct usbmix_connector_map` from `mixer.h`.
- Integration role: `mixer.c` consults these tables through `find_map()`, `check_mapped_name()`, `check_mapped_dB()`, `check_mapped_selector_name()`, `delegate_notify()`, and BADD control construction. These tables directly influence final ALSA control names, whether controls are omitted, and how jack notifications are redirected.
- Risks: the tables encode many firmware- and board-specific assumptions, including guessed dB ranges and comments that specific controls are “bogus”, “broken response”, or “disabled”. A bad entry can silently hide working controls or expose misleading ones. Because the file is compiled by inclusion rather than as a separate module, type/layout changes in `mixer.c` can break it implicitly.
- Study notes: treat this file as policy, not just labels. `NULL` entries are functional suppressions, connector maps rewrite notification targets, and BADD maps compensate for devices that lack normal class-specific topology descriptors. No tests or validation tables are shown here, so the correctness boundary is largely empirical device compatibility.

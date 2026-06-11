# Research: sources/bpf-next/drivers/macintosh/mediabay.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/mediabay.c`
Purpose: polling-based media-bay hotplug/power/reset state machine for specific PowerBook families.

Important symbols/configuration: `struct mb_ops` abstracts chipset differences; `struct media_bay_info` stores per-bay state; timing constants `MB_POLL_DELAY`, `MB_STABLE_DELAY`, `MB_POWER_DELAY`, `MB_RESET_DELAY`, `MB_SETUP_DELAY`, `MB_IDE_WAIT`; states `mb_empty`..`mb_powering_down`; exported helpers `check_media_bay()`, `lock_media_bay()`, `unlock_media_bay()`.

Dependencies: MacIO bus/driver model, chipset register definitions (`ohare`, `heathrow`, `keylargo`), kernel thread polling, PM hooks, device iteration for hotplug notifications.

Integration role: a `macio_driver` binds to `"media-bay"` nodes, maps control registers, polls insertion/removal, powers devices up/down, toggles resets, and notifies child MacIO drivers via `mediabay_event`.

Risks: global fixed-size `media_bays[MAX_BAYS]` and `media_bay_count++` assume at most two bays; thread handle from `kthread_run()` is discarded and never stopped; all hotplug is polling because interrupt behavior is unreliable; register mapping aligns resource down manually instead of using exact resource.

Study notes: unsupported device type transitions are forced through `MB_NO` to guarantee reset; IDE devices get an extra reset stage; suspend/resume revalidates bay content before restoring power.

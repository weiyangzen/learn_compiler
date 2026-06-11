# Research: sources/bpf-next/sound/hda/common/jack.c

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/jack.c`
Implements HDA jack table management, presence sensing, unsolicited-event handling, polling fallback, jack kcontrol creation, gating logic, and button/key routing.

Important symbols and flow:
- `is_jack_detectable()` checks codec-wide disable flags, pin caps, default-config `NO_PRESENCE`, and unsol/polling availability.
- `snd_hda_jack_tbl_new()` creates per-pin/per-device entries while reusing tags across DP MST device entries on the same NID.
- `jack_detect_update()` refreshes cached sense, applies phantom/gating behavior, and cascades dirtiness to gated jacks.
- `snd_hda_jack_detect_enable_callback_mst()` enables unsolicited responses unless polling is configured.
- `snd_hda_jack_add_kctls()` auto-creates ALSA jack objects from `auto_pin_cfg`; naming special-cases headphone mics.
- `snd_hda_jack_unsol_event()` and `snd_hda_jack_poll_all()` are the two event ingestion paths; both feed callbacks then `snd_hda_jack_report_sync()`.

Dependencies and integration:
- Uses parser metadata from `hda_auto_parser.h`, public structures from `hda_jack.h`, and codec helpers from `hda_local.h`.
- Codec PM/resume code marks all jacks dirty and triggers sync/polling from `codec.c`.

Risks and notable behaviors:
- Gating relationships make report order important; `snd_hda_jack_report_sync()` intentionally updates all cached states before reporting.
- DP MST handling shares tags across same-NID device entries to avoid duplicate unsolicited setup.
- Button routing can redirect from a key-generating pin to another jack record; debugging requires checking `key_report_jack`, not just `button_state`.

Study notes:
- This file is the authoritative implementation for the abstractions declared in `hda_jack.h`.
- The jack table is both cache and event-routing graph; it is more than a simple list of pins.

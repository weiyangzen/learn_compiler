# Research: sources/bpf-next/sound/usb/mixer.h

Source group: `group-004406-d939e85130d5`
Grouped report: `Docs/researches/groups/group-004406-d939e85130d5_research.md`

## `sources/bpf-next/sound/usb/mixer.h`
- Purpose: public/internal interface definition for the USB mixer subsystem used by the USB audio driver.
- Important symbols: `struct usb_mixer_interface` is the long-lived per-control-interface object; `struct usb_mixer_elem_list` is the per-unit linked-list node registered against `id_elems`; `struct usb_mixer_elem_info` is the standard mixer-control payload holding control id, channel mask, ranges, dB data, cache, and callbacks. `struct usbmix_connector_map` defines notification delegation for connector/jack events.
- Configuration surface: `MAX_CHANNELS` is 64; value-type enum distinguishes boolean/inverted boolean/signed and unsigned 8/16/32-bit controls plus `USB_MIXER_BESPOKEN`. The `for_each_mixer_elem` and `mixer_elem_list_to_info` macros are central to unit-id based lookup and notification fanout.
- Dependencies: this header depends on ALSA info/control types and forward-declared USB-audio types coming from other internal headers. The function declarations mirror the implementation entry points in `mixer.c` and allow mixer quirks or related driver code to reuse standard control creation paths.
- Integration role: exposes creation/destruction-adjacent operations (`snd_usb_create_mixer`, suspend/resume, disconnect), cache-backed value IO (`snd_usb_set_cur_mix_value`, `snd_usb_get_cur_mix_value`), notification entry points, and the exported standard feature-unit template `snd_usb_feature_unit_ctl`.
- Risks: the data model looks narrower than its advertised channel limit. `cmask` is `u64`, but `cached`, `ch_readonly`, and `master_readonly` are `unsigned int`/`int`; the implementation uses `BIT(channel)` with `MAX_CHANNELS == 64`, so cache/read-only tracking can truncate on wider channel counts. That mismatch is worth checking before trusting high-channel-count devices.
- Study notes: this header is the quickest way to understand object ownership. `usb_mixer_elem_list` is the common base, while `usb_mixer_elem_info` is the standard-control specialization used by most code paths in `mixer.c`.

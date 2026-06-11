# Research: sources/bpf-next/sound/soc/soc-usb.c

Source group: `group-004386-d18027f8b087`
Grouped report: `Docs/researches/groups/group-004386-d18027f8b087_research.md`

## `sources/bpf-next/sound/soc/soc-usb.c`
- Purpose: small SoC USB offload coordination layer linking ASoC backend components with USB-audio device discovery, jack exposure, route queries, and connect/disconnect notifications.
- Important symbols/config:
  - Global `usb_ctx_list` guarded by `ctx_mutex` tracks registered `snd_soc_usb` ports.
  - `snd_soc_find_phandle()` reads optional `usb-soc-be` phandle; fallback matching uses the device’s own OF node.
  - `snd_soc_usb_setup_offload_jack()` creates a `SND_JACK_USB` jack and binds it to the component.
  - `snd_soc_usb_update_offload_route()` delegates route selection/status to `ctx->update_offload_route_info`.
  - `snd_soc_usb_allocate_port()/free_port()/add_port()/remove_port()` manage backend context lifecycle.
  - `snd_soc_usb_connect()/disconnect()` propagate USB device events through `connection_status_cb`.
- Dependencies:
  - Device tree OF APIs, USB core device objects, ASoC component/jack APIs, and USB audio internals via `../usb/card.h` (`snd_usb_find_suppported_substream`, `snd_usb_rediscover_devices`).
- Integration role:
  - Provides the bridge between USB audio enumeration and ASoC offload-capable backend logic, including private-data lookup and format support checks for requested PCM params.
- Risks:
  - Matching by OF node/phandle assumes stable DT relationships; non-DT or ambiguous nodes fall back to direct-node lookup only.
  - `snd_soc_usb_remove_port()` is silent if the port is absent; misuse can go unnoticed.
  - `snd_soc_usb_find_supported_format()` depends on USB-audio internal helper naming/behavior and returns only supported/unsupported, not richer diagnostics.
- Study notes:
  - This is coordination code, not streaming code; actual offload policy lives behind callbacks stored in `struct snd_soc_usb`.
  - `snd_soc_usb_add_port()` forces `snd_usb_rediscover_devices()`, which is the visible hook tying ASoC registration to USB side re-evaluation.

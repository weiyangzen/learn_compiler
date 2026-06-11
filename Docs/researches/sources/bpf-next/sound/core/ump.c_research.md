# Research: sources/bpf-next/sound/core/ump.c

Source group: `group-004212-5d999dc399c4`
Grouped report: `Docs/researches/groups/group-004212-5d999dc399c4_research.md`

## `sources/bpf-next/sound/core/ump.c`
Purpose: ALSA Universal MIDI Packet core: UMP endpoint/block management, rawmidi integration, stream-message parsing, endpoint discovery, optional sequencer hookup, and optional legacy rawmidi bridging.

Important symbols/configuration:
- Endpoint lifecycle: `snd_ump_endpoint_new`, `snd_ump_parse_endpoint`, `snd_ump_receive`, `snd_ump_transmit`.
- Block lifecycle: `snd_ump_block_new`, `snd_ump_update_group_attrs`.
- Stream-message handlers: `ump_handle_ep_info_msg`, `ump_handle_device_info_msg`, `ump_handle_ep_name_msg`, `ump_handle_product_id_msg`, `ump_handle_stream_cfg_msg`, `ump_handle_fb_info_msg`, `ump_handle_fb_name_msg`.
- Request/response path: `ump_request_open`, `ump_req_msg`, `create_block_from_fb_info`.
- Optional legacy support under `CONFIG_SND_UMP_LEGACY_RAWMIDI`: `snd_ump_attach_legacy_rawmidi`, conversion helpers, legacy naming/mapping/open/close.

Dependencies/integration:
- Built atop ALSA rawmidi, optional sequencer device registration, proc info, and conversion helpers from `ump_convert.c`.
- Uses UMP metadata and parsing macros/types from `sound/ump.h` and `sound/ump_convert.h`.

Integration role:
- Provides the kernel-side abstraction for MIDI 2.0/UMP devices while still allowing legacy MIDI 1.0 rawmidi exposure when configured.
- Discovery logic actively queries endpoints for EP info, device info, names, protocol, and function blocks.

Risks:
- `snd_ump_receive()` assumes input is CPU-native-endian UMP words; drivers must normalize before calling.
- Parsing/discovery is synchronous and timeout-based (`wait_event_timeout(..., 500ms)`), so non-responsive devices degrade to `-ENODEV`.
- Static-block endpoints intentionally suppress later FB updates; dynamic devices rely on change-detection logic.
- Legacy bridging adds shared state across group mappings, per-group converters, and additional rawmidi open paths.

Study notes:
- The most important flow is `snd_ump_parse_endpoint()` plus `ump_handle_stream_msg()`.
- Group attributes are derived from function blocks, not raw packets directly.
- The core rawmidi device is UMP-native; the legacy rawmidi device is an optional compatibility layer.

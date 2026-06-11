# Research: sources/bpf-next/sound/hda/core/device.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/device.c`
Purpose: codec-device core: device creation/registration, node discovery, verb helpers, PCM capability parsing, power helpers, and vendor/chip naming.

Important symbols/configuration:
- Lifecycle: `snd_hdac_device_init/exit/register/unregister()`.
- Command helpers: `snd_hdac_read()`, `_snd_hdac_read_parm()`, `snd_hdac_override_parm()`, `snd_hdac_codec_read/write()`.
- Topology queries: `snd_hdac_get_sub_nodes()`, `snd_hdac_refresh_widgets()`, `snd_hdac_get_connections()`.
- Format helpers: `snd_hdac_stream_format_bits()`, `snd_hdac_stream_format()`, `snd_hdac_spdif_stream_format()`, `snd_hdac_query_supported_pcm()`, `snd_hdac_is_supported_format()`.
- PM helpers under `CONFIG_PM`.

Dependencies:
- HDA bus type, regmap helpers, widget sysfs hooks, runtime PM, PCM core types.

Integration role:
- Turns a raw codec address on a bus into a Linux device with discovered function groups, widget cache/sysfs, naming, and verb accessors.

Risks:
- `snd_hdac_device_unregister()` removes from the bus list, and `snd_hdac_device_exit()` also removes; callers must respect intended lifecycle split to avoid depending on the internal list-empty guard.
- Many reads collapse errors to `-1` or `0`, so bad hardware and unsupported capability cases often converge.
- Connection-list parsing tolerates malformed range/null values but can silently degrade.

Study notes:
- `setup_fg_nodes()` and `snd_hdac_refresh_widgets()` are the key early topology steps after vendor/subsystem/revision reads.
- Vendor names come from a small static table with fallback `Generic %04x`.

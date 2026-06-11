# Research: sources/bpf-next/sound/hda/common/codec.c

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/codec.c`
Core HDA codec implementation file. It owns codec lifecycle, verb transport retry logic, widget/pin cache population, mixer/control helpers, PCM registration, SPDIF helpers, stream setup/cleanup, jack polling, and runtime/system PM entry points.

Important symbols and state:
- `codec_exec_verb()` / `call_exec_verb()` wrap bus verb I/O with `cmd_mutex`, PM guards, retry-on-`-EAGAIN`, and optional bus reset fallback via `bus->response_reset`.
- Connection caching is centered on `struct hda_conn_list`, `snd_hda_get_conn_list()`, `snd_hda_override_conn_list()`, and `snd_hda_get_conn_index()`.
- Pin config state is layered: `user_pins` under `CONFIG_SND_HDA_RECONFIG`, then `driver_pins`, then `init_pins`; `snd_hda_codec_get_pincfg()` resolves in that order.
- Stream programming is cached in `struct hda_cvt_setup`; `snd_hda_codec_setup_stream()` and `__snd_hda_codec_cleanup_stream()` avoid redundant converter verbs and track cross-codec stream-tag conflicts with `dirty`.
- SPDIF control state lives in `codec->spdif_out` plus helpers like `convert_from_spdif_status()`, `snd_hda_create_dig_out_ctls()`, `snd_hda_spdif_ctls_assign()`, and shared-analog/SPDIF logic in `snd_hda_multi_out_*`.
- PM path is consolidated in `hda_set_power_state()`, `hda_call_codec_suspend()`, `hda_call_codec_resume()`, and `hda_codec_driver_pm`.

Dependencies and integration:
- Heavily depends on generic HD-audio core/regmap APIs (`snd_hdac_*`, `snd_hda_*`) plus ALSA control/PCM/jack infrastructure.
- Uses local helpers from `hda_local.h`, jack helpers from `hda_jack.h`, beep hooks from `hda_beep.h`, and hwdep/sysfs helpers.
- Serves as the glue layer between per-codec drivers (`hda_codec_driver->ops`) and the controller/bus layer in `controller.c`.

Risks and notable behaviors:
- Many caches are mutable and sometimes only lightly synchronized; comments explicitly warn `snd_hda_get_conn_list()` callers about concurrent override hazards.
- `snd_hda_codec_device_init()` uses `vsprintf()` into a fixed 31-byte buffer; safety depends on callers providing bounded format output.
- Power state transitions intentionally sleep on D3 entry and may retry up to 10 times; codec-specific filters can leave widgets at non-D0 states even after global resume.
- Stream cleanup defers actual hardware reset unless `do_now` or `no_sticky_stream`; stale `dirty` handling matters for stream-tag reuse.
- SPDIF state is split between cached control words and live widget assignment; reassignment/unassignment bugs would be easy to introduce.

Study notes:
- Read this file as the canonical map of `struct hda_codec` state machines: cache fill on probe, driver callbacks during build/init, runtime PM, and teardown.
- The mixer helper callbacks here explain most `HDA_CODEC_*` macros declared in `hda_local.h`.
- The DP MST helpers (`snd_hda_get_num_devices()`, `snd_hda_set_dev_select()`) are narrow but important for HDMI/DP pin behavior.

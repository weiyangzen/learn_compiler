# Research: sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform-compress.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform-compress.c`
- Purpose: ALSA compressed-audio frontend for SST. It maps `snd_compress_ops` callbacks to `compress_sst_ops` provided by the SST core device.
- Important symbols: `sst_platform_compr_open/free/set_params/trigger/pointer/ack/get_caps/get_codec_caps/set_metadata`, and callback trampolines `sst_compr_fragment_elapsed()` / `sst_drain_notify()`.
- Dependencies: Uses global `sst`, `struct sst_runtime_stream`, `struct snd_sst_params`, and helper `sst_fill_stream_params()` from the PCM/platform layer. Codec parameter filling is limited to MP3 and AAC in visible code.
- Integration role: Allocates per-stream runtime state, powers the DSP, constructs firmware stream params, forwards lifecycle operations to `sst->compr_ops`, and exposes timestamps/caps to ALSA compress userspace.
- Risks: `sst_platform_compr_free()` ignores `ret_val` and always returns `0`; unsupported codec formats are rejected early; `pointer()` uses `do_div()` on a copy of `copied_total`, which is fine but a detail easy to misread. Open path powers DSP before full stream allocation.
- Study notes: This is thin glue; most real work is in `sst_drv_interface.c` and `sst_stream.c`. The callback registration in `set_params()` is the link that lets DSP async events drive `snd_compr_fragment_elapsed()` and drain notification.

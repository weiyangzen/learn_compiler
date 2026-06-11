# Research: sources/bpf-next/sound/hda/common/controller.c

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/controller.c`
Implements the common Intel HDA controller side: PCM ops bound to ALSA substreams, command/response transport, IRQ handling, codec probing, stream object allocation, and optional DSP-loader support.

Important symbols and flow:
- PCM open/prepare/trigger/close live in `azx_pcm_open()`, `azx_pcm_prepare()`, `azx_pcm_trigger()`, `azx_pcm_close()`. They bridge ALSA runtime state to `snd_hdac_stream_*` and codec `hinfo->ops`.
- `azx_pcm_hw_params()` builds BDLE periods; `azx_pcm_hw_free()` tears stream state down and calls `snd_hda_codec_cleanup()`.
- Transport fallback ladder is in `azx_rirb_get_response()`: normal RIRB, polling mode, MSI disable, bus reset retry, then `single_cmd` mode.
- Single-command PIO path is implemented by `azx_single_send_cmd()` / `azx_single_get_response()` and selected by `chip->single_cmd` or `bus->use_pio_for_commands`.
- Probe and setup logic is spread across `azx_bus_init()`, `azx_probe_codecs()`, `azx_codec_configure()`, `azx_init_streams()`, and `snd_hda_attach_pcm_stream()`.
- `azx_interrupt()` handles both stream IRQs and RIRB response servicing, carefully clearing RIRB interrupt status before buffer update to avoid polling fallback races.

Dependencies and integration:
- Uses controller definitions from `hda_controller.h`, local codec-side APIs from `hda_local.h`, and tracepoints from `controller_trace.h`.
- Calls into codec core via `snd_hda_codec_new()`, `snd_hda_codec_prepare()`, `snd_hda_power_up/down()`, and stream delay hooks.
- Builds on generic `hdac_bus`/`hdac_stream` APIs for ring buffers, command transport, DMA, and time counters.

Risks and notable behaviors:
- Trigger uses grouped stream sync bits and modifies hardware under `reg_lock`; ordering matters for start/stop synchronization.
- Probe failures reset the whole chip because accesses to nonexistent codecs can poison later communication.
- `azx_get_sync_time()` is x86-only and retries around wall-clock rollover; timestamp consumers must handle `-EIO`/`-ENXIO`.
- `snd_hda_attach_pcm_stream()` silently continues on some attach failures higher up; device discovery may degrade rather than fail hard.
- Runtime timestamp capabilities are selectively disabled for capture due to unresolved digital-input handling.

Study notes:
- This is the controller-side counterpart to `codec.c`: controller owns DMA, stream tags, probe, interrupts; codec owns widget semantics.
- The fallback path in `azx_rirb_get_response()` is central to resilience and explains why codec verb execution retries on `-EAGAIN`.
- DSP loader code under `CONFIG_SND_HDA_DSP_LOADER` temporarily commandeers a playback stream and restores saved state.

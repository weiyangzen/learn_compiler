# Research: sources/bpf-next/drivers/most/most_snd.c

Source group: `group-002329-5653e71b596f`
Grouped report: `Docs/researches/groups/group-002329-5653e71b596f_research.md`

## `sources/bpf-next/drivers/most/most_snd.c`
Purpose: ALSA PCM adapter for MOST synchronous audio channels. It binds `most_component comp` into MOST core, turns MOST channel config into ALSA PCM devices, and copies audio between MOST MBOs and ALSA ring buffers.

Important symbols/configuration: `struct channel` tracks PCM runtime state, copy routine, playback kthread, and ring positions; `struct sound_adapter` groups channels per `most_interface`; `MOST_PCM_INFO` sets fixed mmap/interleaved/block-transfer capabilities; `split_arg_list()` parses configfs-style audio format strings like `<channels>x<samplebits>`; `audio_set_hw_params()` hard-codes 48 kHz and validates `cfg->subbuffer_size == channels * sample_bytes`; `pcm_prepare()` selects endian-conversion copy helpers (`swap_copy16/24/32`) based on ALSA format and direction.

Dependencies: ALSA core/PCM APIs, MOST core (`most_register_component`, `most_start_channel`, `most_get_mbo`, `most_submit_mbo`, completion callbacks), kernel threading/waitqueues, linked-list management.

Integration role: `audio_probe_channel()` creates PCM devices per MOST channel, `cfg_complete` registers the card once configuration is complete, `audio_rx_completion()` feeds capture into ALSA buffers, and `audio_tx_completion()` wakes the playback thread so TX MBOs can be filled from ALSA.

Risks: lifetime/concurrency is delicate because completions dereference `channel->substream` and ring state without explicit locking; `copy_data()` assumes buffer/frame geometry stays consistent with runtime setup; TX uses a kthread only for playback, while RX completion runs in callback context; failure paths call `release_adapter()` broadly, so mixed-channel probe failures can tear down other channels on the same adapter.

Study notes: trace `audio_probe_channel() -> pcm_open()/prepare()/trigger() -> copy_data()` for the main data path. The driver only supports synchronous MOST audio with fixed 48 kHz and derives sample format entirely from the external `arg_list` plus `cfg->subbuffer_size`.

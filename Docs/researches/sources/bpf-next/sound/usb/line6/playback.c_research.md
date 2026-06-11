# Research: sources/bpf-next/sound/usb/line6/playback.c

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/line6/playback.c`
- **Purpose:** Core USB-iso playback path for Line 6 PCM devices. It prepares output URBs from the ALSA ring buffer, applies software volume/monitoring/impulse-test transforms, and feeds period notifications back to ALSA.
- **Important symbols:** `change_volume()` handles 16-bit stereo (`bytes_per_frame == 4`) and packed 24-bit stereo (`== 6`); `create_impulse_test_signal()` reuses `prev_fbuf` and injects an impulse byte periodically; `submit_audio_out_urb()` computes packet lengths from `rates.rats[0]` and `intervals_per_second`; `audio_out_callback()` rotates URBs and calls `snd_pcm_period_elapsed()`.
- **Dependencies:** ALSA PCM runtime (`snd_pcm_runtime`, `snd_pcm_ops`), USB URBs/iso packet descriptors, Line 6 capture helpers (`line6_capture_copy`, `line6_capture_check_period`), and Line 6 PCM/core state from `driver.h`, `pcm.h`, `capture.h`.
- **Integration role:** Exported `snd_line6_playback_ops` plugs into per-device PCM setup; `line6_create_audio_out_urbs()` allocates/fills constant URB fields, and `line6_submit_audio_out_all_urbs()` primes the playback queue.
- **Risks:** `submit_audio_out_urb()` logs `usb_submit_urb()` failure but still returns `0`, so callers cannot distinguish submit failure from success. The file explicitly warns `LINE6_ISO_PACKETS != 1` may break sizing logic. Software monitor mixing only supports 4-byte frames. The monitor-path condition mixes `test_bit()` with raw truthiness checks on `out.running` / `in.running`, which is a consistency hazard if those fields are bitmasks.
- **Study notes:** Trace `prev_fbuf` ownership across capture/playback; it is the handoff point for impulse generation and software monitoring. The packet-size algorithm is rate-rational rather than fixed-size, so `prev_fsize`, `out.count`, `frame_increment`, and `frame_factor` are the key timing variables.

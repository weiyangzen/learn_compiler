# Research: sources/bpf-next/drivers/media/usb/go7007/snd-go7007.c

Source group: `group-002255-e4c96053ecee`
Grouped report: `Docs/researches/groups/group-002255-e4c96053ecee_research.md`

## `sources/bpf-next/drivers/media/usb/go7007/snd-go7007.c`
- Purpose: ALSA PCM capture frontend for GO7007 audio streams, presenting the board’s USB audio bulk endpoint as a simple stereo 48 kHz capture device.
- Important symbols: module params `index[]`, `id[]`, `enable[]`; runtime state `struct go7007_snd`; fixed hardware caps `go7007_snd_capture_hw`.
- Data path: `parse_audio_stream_data()` is installed into `go->audio_deliver` during `hw_params`, copies incoming USB audio into the ALSA ring buffer, advances `hw_ptr`, tracks period availability, and raises `snd_pcm_period_elapsed()` when enough frames accumulate.
- PCM ops: only one substream is allowed; `trigger(START)` just arms notification, while `STOP` clears indices and availability. `pointer()` reports `hw_ptr`.
- Dependencies/integration: `go7007_usb_read_audio_pipe_complete()` in `go7007-usb.c` calls `go->audio_deliver`; init/registering the card also takes a `v4l2_device` ref via `v4l2_device_get()` so the media device survives while ALSA is open.
- Risks/study notes: format/rate are hardcoded to 16-bit stereo 48 kHz even though `go7007_board_info` carries audio clock parameters for multiple boards. `parse_audio_stream_data()` assumes `gosnd->substream` and runtime are valid when audio callbacks arrive, so ordering between stream transport and ALSA setup matters.

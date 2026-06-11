# Research: sources/bpf-next/sound/drivers/aloop.c

Source group: `group-004212-5d999dc399c4`
Grouped report: `Docs/researches/groups/group-004212-5d999dc399c4_research.md`

## `sources/bpf-next/sound/drivers/aloop.c`
Purpose: ALSA loopback soundcard driver providing paired playback/capture PCM devices, with either jiffies-based timing or an external ALSA timer source.

Important symbols/configuration:
- Module params: `index`, `id`, `enable`, `pcm_substreams`, `pcm_notify`, `timer_source`.
- Core structs: `loopback`, `loopback_cable`, `loopback_pcm`, `loopback_setup`, `loopback_ops`.
- Timer backends:
  - Jiffies backend via `loopback_jiffies_timer_*`.
  - ALSA timer backend via `loopback_snd_timer_*`, using `snd_timer_instance`.
- PCM ops: `loopback_open/close`, `loopback_prepare`, `loopback_trigger`, `loopback_pointer`.
- Mixer/control plane: “PCM Rate Shift 100000”, “PCM Notify”, read-only slave status/format/rate/channels/access controls.
- Proc/debug hooks: per-cable proc entries and writable `timer_source`.

Dependencies/integration:
- Depends on ALSA PCM/control/info/timer core and platform-device registration.
- External timer mode integrates directly with `sound/core/timer.c` via `snd_timer_open/start/stop/close` and timer callbacks.

Integration role:
- Virtual PCM endpoint for loopback/testing/synchronization; can slave timing to another ALSA timer source rather than local jiffies.
- Maintains paired “cables” connecting playback on one side to capture on the other.

Risks:
- Complex locking across `cable_lock`, `cable->lock`, and ALSA timer locks; comments explicitly document deadlock avoidance.
- Format/rate/channel/access mismatches can force capture stop or return errors depending on side/state.
- External timer mode requires loopback period size to match timer card resolution; mismatch leads to XRUN handling.
- Buffer copy logic branches for interleaved vs non-interleaved access and draining state; these are key correctness hot spots.

Study notes:
- Understand the two timing modes separately first; they share PCM ops but differ substantially in state progression.
- `loopback_check_format()`, `copy_play_buf()`, and `loopback_snd_timer_period_elapsed()` are the most behavior-dense functions.

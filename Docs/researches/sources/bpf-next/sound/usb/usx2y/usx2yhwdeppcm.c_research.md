# Research: sources/bpf-next/sound/usb/usx2y/usx2yhwdeppcm.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/usx2yhwdeppcm.c`
- Purpose: alternate “rawusb” / hwdep-PCM path for low-latency mmap-based audio transport on legacy US-X2Y devices.
- Important symbols/configuration: includes `usbusx2yaudio.c` directly, defines hwdep-PCM-specific retire/prepare/URB-start paths, exports `usx2y_hwdep_pcm_new()`, and uses shared memory `struct snd_usx2y_hwdep_pcm_shm`.
- Dependencies/integration: only compiled meaningfully when `nr_of_packs()==1`; shares state with normal PCM via `struct usx2ydev` and reuses many helpers from the normal audio path; exposes a separate hwdep node and PCM device.
- Risks/study notes: direct inclusion of another `.c` file is unusual and raises maintenance risk; synchronization relies heavily on shared-memory counters and `volatile`, not rich locking; `usx2y_usbpcm_usbframe_complete()` visibly calls `usx2y_hwdep_urb_play_prepare()` twice in sequence, which is a notable point to inspect.

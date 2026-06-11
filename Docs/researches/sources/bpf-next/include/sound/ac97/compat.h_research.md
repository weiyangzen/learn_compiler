# Research: sources/bpf-next/include/sound/ac97/compat.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/sound/ac97/compat.h`
This is a compatibility shim between the newer `ac97_codec_device` world and older `struct snd_ac97` users. It exposes only `snd_ac97_compat_alloc()` and `snd_ac97_compat_release()`, and depends on the legacy `<sound/ac97_codec.h>` API plus the codec device type from the new bus layer. Its integration role is transitional: drivers or helpers still written against `snd_ac97` can be bridged onto the newer codec-device model. Study note: because the header is explicitly about backward compatibility, treat it as an adapter boundary and look for ownership/lifetime rules in the implementation before assuming the wrapped `snd_ac97` mirrors the underlying codec object one-to-one.

# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-alsa-main.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-alsa-main.c`
- Purpose: ALSA card registration layer that attaches an ALSA capture interface to an existing ivtv V4L2 device.
- Key symbols/config: module params are `debug` and `index[]`; `snd_ivtv_init()` allocates the ALSA card, wraps it in `struct snd_ivtv_card`, creates the PCM device, and registers it; module init sets global hook `ivtv_ext_init = &ivtv_alsa_load`, so ivtv core can invoke this extension when devices appear.
- Dependencies/integration/risks: depends on ivtv core exposing `ivtv_ext_init`, stream arrays, and V4L2 device lifetime; load/unload walks PCI driver devices and frees attached ALSA cards indirectly; error paths mix `snd_card_free(sc)` with explicit `kfree(itvsc)`, so ownership of `sc->private_data` is worth following carefully when studying double-free resilience.

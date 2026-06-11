# Research: sources/bpf-next/sound/pci/ctxfi/xfi.c

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/ctxfi/xfi.c`
- Purpose: top-level PCI driver module for Creative X-Fi cards, selecting 20K1 vs 20K2 backends and creating ALSA card instances.
- Important symbols/config: module params `reference_rate`, `multiple`, `index`, `id`, `enable`, `subsystem`; PCI ID table `ct_pci_dev_ids`; `ct_card_probe()/remove()`; PM hooks forwarding to `ct_atc`.
- Dependencies/integration: depends on `ctatc.h` and `cthardware.h`; probe creates `snd_card`, validates module params, calls `ct_atc_create()`, then `ct_atc_create_alsa_devs()`.
- Risks/study notes: `dev` is static and global across probes; invalid module params are coerced with warnings; actual chip/card differentiation happens below this layer.

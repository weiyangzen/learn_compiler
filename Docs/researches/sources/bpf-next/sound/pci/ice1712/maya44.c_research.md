# Research: sources/bpf-next/sound/pci/ice1712/maya44.c

Source group: `group-004249-21d7d16a84fb`
Grouped report: `Docs/researches/groups/group-004249-21d7d16a84fb_research.md`

## `sources/bpf-next/sound/pci/ice1712/maya44.c`
- Board support for ESI Maya44 using two WM8776 codecs. It builds codec register caches, mixer controls, capture-source selection, GPIO-backed switches, and custom playback-routing semantics different from the generic VT1724 route control.
- Important symbols are `struct snd_wm8776`, `struct snd_maya44`, the `vol_info[]` table describing WM8776 register layouts, `wm8776_write_bits()`, GPIO helpers such as `maya_set_gpio_bits()`, and `set_rate()` which updates WM8776 master-mode clock ratio bits when the main driver changes sample rate.
- Integration is via `maya44_init()` setting `ice->hw_rates`, `ice->gpio.set_pro_rate`, `ice->force_rdma1 = 1`, and `ice->own_routing = 1`; control construction then hangs off `maya44_add_controls()`. The file relies on generic VT1724 GPIO helpers and standard ALSA kcontrol plumbing.
- Risks/study notes: register state is software-cached rather than read back, some control semantics are inverted by hardware wiring, only a subset of route outputs is exposed (`count = 4` with a FIXME for the rest), and rate support is narrower than the generic driver’s maximum. The control tables are the fastest way to understand user-visible behavior.

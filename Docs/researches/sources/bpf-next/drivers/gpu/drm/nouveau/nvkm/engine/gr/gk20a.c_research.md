# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/gk20a.c

Source group: `group-001743-b75fe6a57501`
Grouped report: `Docs/researches/groups/group-001743-b75fe6a57501_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/gk20a.c`
Purpose: Tegra GK20A path that loads GR state from firmware blobs instead of static C arrays, and provides helpers to translate blob formats into `gf100_gr_pack`/method lists. Important symbols: `gk20a_gr_av_to_init_()`, `gk20a_gr_aiv_to_init()`, `gk20a_gr_av_to_method()`, `gk20a_gr_wait_mem_scrubbing()`, `gk20a_gr_init()`, `gk20a_gr_load_{net,sw}()`, and `gk20a_gr_load()` firmware wiring. Integration/risk/study notes: this is the software-netlist bridge later reused by GM200/GA102 loaders; visible risks include the hard `max_classes = 16` limit and `gk20a_gr_load_net()` returning `0` even if the converter failed, which can mask parse/allocation errors.

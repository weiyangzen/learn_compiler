# Research: sources/bpf-next/sound/ppc/burgundy.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/burgundy.c`
- Purpose: low-level mixer and register programming for Burgundy-based PowerMac audio hardware.
- Important symbols: `snd_pmac_burgundy_wcw/rcw/wcb/rcb()` implement multi-byte register accesses through the AWACS-compatible command window; `BURGUNDY_*` macros generate ALSA controls for word/byte volume, gain, and switches; `snd_pmac_burgundy_init()` writes defaults and builds the control set.
- Dependencies: `pmac.h`, `burgundy.h`, Open Firmware compatibility checks, ALSA controls.
- Integration role: chosen by `powermac.c` for `PMAC_BURGUNDY`; installs model-specific mixers and automute callbacks.
- Risks: register programming is timing-sensitive with short busy/extend waits. Mixer definitions encode addresses and bit positions in `private_value`, making mistakes hard to audit. `chip->master_sw_ctl` is reassigned multiple times during setup, so only the latest control remains referenced for notifications.
- Study notes: iMac vs non-iMac paths materially differ in input/output routing. Unlike AWACS, Burgundy control reads back hardware state instead of relying only on a software register cache.

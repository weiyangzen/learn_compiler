# Research: sources/bpf-next/sound/pci/asihpi/Makefile

Source group: `group-004235-3f5d1b3fe6c2`
Grouped report: `Docs/researches/groups/group-004235-3f5d1b3fe6c2_research.md`

## `sources/bpf-next/sound/pci/asihpi/Makefile`
- Kbuild fragment for the AudioScience ASIHPI driver.
- `snd-asihpi-y` aggregates `asihpi.o` with the HPI transport/support objects: `hpioctl.o`, `hpimsginit.o`, `hpicmn.o`, `hpifunc.o`, `hpidebug.o`, `hpidspcd.o`, `hpios.o`, `hpi6000.o`, `hpi6205.o`, and `hpimsgx.o`.
- `obj-$(CONFIG_SND_ASIHPI) += snd-asihpi.o` makes the whole multi-object module conditional on `CONFIG_SND_ASIHPI`.
- Integration role: this file shows that [`asihpi.c`](sources/bpf-next/sound/pci/asihpi/asihpi.c) is only the ALSA-facing layer; most HPI protocol, DSP-code, and hardware-family support lives in companion objects.

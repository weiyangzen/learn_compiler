# Research: sources/bpf-next/sound/pci/oxygen/xonar_hdmi.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar_hdmi.c`
UART protocol helper for HDMI-equipped Xonar models. It formats command packets with checksums, initializes the HDMI controller, updates HDMI audio parameters from ALSA hw_params, narrows PCM hardware rates for HDMI-capable multichannel playback, and parses simple `"OK"` acknowledgements from UART input. This integrates through `xonar_pcm179x.c` model hooks; risk is protocol opacity because most command meanings are hard-coded and only lightly documented.

# Research: sources/bpf-next/drivers/media/pci/intel/ivsc/mei_csi.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ivsc/mei_csi.c`
- Purpose: MEI client plus V4L2 subdevice bridge for IVSC-controlled CSI-2 routing and link configuration.
- Key symbols/config: firmware commands are minimal (`CSI_SET_OWNER`, `CSI_SET_CONF`), with link frequency quantized by `CSI_LINK_FREQ(x)` into 100 kHz units; the driver exposes a 2-pad subdevice, async-binds the upstream remote sensor, proxies `s_stream`, and publishes a read-only privacy control updated from firmware notifications.
- Dependencies/integration/risks: depends on MEI, V4L2 async graph discovery, `ipu_bridge_init()`, and a visible IPU6 PCI device; `mei_csi_set_stream()` switches CSI ownership to host, programs link parameters from upstream `link_freq`, then starts the remote sensor stream, reverting ownership on failure; streaming state is tracked locally with no refcounting, so concurrent users would rely on higher-level media graph serialization.

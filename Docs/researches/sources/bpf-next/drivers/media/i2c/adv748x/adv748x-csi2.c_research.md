# Research: sources/bpf-next/drivers/media/i2c/adv748x/adv748x-csi2.c

Source group: `group-002129-fccdfc6b5355`
Grouped report: `Docs/researches/groups/group-002129-fccdfc6b5355_research.md`

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x-csi2.c`
- Purpose: CSI-2 transmitter subdevice layer for ADV748X TXA/TXB, covering internal source linking, format propagation, stream forwarding, lane reporting, pixel-rate control, and async endpoint registration.
- Important symbols/configuration: TXA supports `UYVY8_1X16` and `RGB888_1X24`, TXB only `UYVY8_1X16`; `adv748x_csi2_registered()` creates internal media links to AFE/HDMI and chooses default enabled routes; `adv748x_csi2_set_format()` constrains sink formats and mirrors them to the source pad; `V4L2_CID_PIXEL_RATE` is exported as a control updated by source subdevices.
- Dependencies/integration: depends on shared helpers from `adv748x.h`, especially remote-pad lookup and `adv748x_subdev_init`; registers async endpoints from DT and sits between source subdevices and external CSI-2 consumers.
- Risks/study notes: `adv748x_csi2_s_stream()` is purely delegated to the linked upstream source, so TX behavior is graph-driven; TXA/TXB capability differences are easy to miss; internal registration order matters because links to non-forward-path subdevices are created in the `.registered` callback.

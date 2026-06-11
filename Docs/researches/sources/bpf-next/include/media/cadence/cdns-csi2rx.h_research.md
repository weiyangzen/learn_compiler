# Research: sources/bpf-next/include/media/cadence/cdns-csi2rx.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/cadence/cdns-csi2rx.h`
Purpose: tiny driver-facing interface for negotiating pixels-per-clock on Cadence CSI-2 RX output pads. Important symbol: `cdns_csi2rx_negotiate_ppc(struct v4l2_subdev *, unsigned int, u8 *)`. Dependencies: tied to V4L2 subdevice topology via `<media/v4l2-subdev.h>`. Risks/study notes: header exposes only the contract, so call-site review should focus on pad numbering, mutable `ppc` negotiation semantics, and error handling expectations.

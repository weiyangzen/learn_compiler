# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_netvf_main.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_netvf_main.c`
- Purpose: VF PCI driver entry point. It probes the VF PCI device, maps the control BAR and queue BARs, validates firmware ABI/stride, sizes queue mappings from firmware-advertised ring counts, allocates/initializes the `nfp_net` netdev, reads the VF MAC from the control BAR, allocates IRQs, and tears everything down on remove.
- Integration/risk/study notes: this is the VF analogue of PF bring-up but without app/devlink/shared-buffer orchestration. The main risks are BAR sizing/offset math, overlapping TX/RX BAR mapping cases, and strict dependence on the control-BAR ABI from `nfp_net_ctrl.h`.

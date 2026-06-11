# Research: sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc.h

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc.h`
This header is the local ABI for the RZ/V2H IVC driver: register offsets/bitfields, dimension limits, pad indices, supported format descriptor shape, and the top-level `struct rzv2h_ivc` tying together MMIO, clocks/resets, subdev, video node, buffer state, and format state. The main integration points are the helper prototypes (`rzv2h_ivc_init_vdev()`, `rzv2h_ivc_initialise_subdevice()`, MMIO accessors, buffer transfer hooks); study it first because it explains how the subdev/video split shares state and which registers the `.c` files are programming.

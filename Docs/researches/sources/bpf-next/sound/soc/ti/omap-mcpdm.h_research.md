# Research: sources/bpf-next/sound/soc/ti/omap-mcpdm.h

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-mcpdm.h`
Register/bitfield header and one exported helper prototype for McPDM. It defines IRQ/DMA/control/fifo/offset registers, enable masks for uplink/downlink channels, threshold maxima, and offset field encodings consumed by `omap-mcpdm.c` and machine drivers. Integration role is hardware ABI description plus the public `omap_mcpdm_configure_dn_offsets()` hook. Risk is raw-bitfield misuse; callers must pass already range-limited trim values. Study notes: channel-enable macros are 1-based and map uplink/downlink into different bit positions.

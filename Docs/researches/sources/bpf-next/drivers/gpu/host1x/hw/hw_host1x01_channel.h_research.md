# Research: sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_channel.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_channel.h`
Defines older channel register offsets and field helpers (`DMASTART`, `DMAPUT`, `DMAGET`, `DMAEND`, `DMACTRL`, FIFO status). Dependencies are only basic types/bitops through enclosing headers. Integration role: feeds template backends for Tegra20/30. Risk/study note: these helper macros encode ABI-critical register layout and are easy to drift from hardware docs.

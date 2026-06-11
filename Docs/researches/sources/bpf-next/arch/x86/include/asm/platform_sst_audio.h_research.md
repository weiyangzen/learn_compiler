# Research: sources/bpf-next/arch/x86/include/asm/platform_sst_audio.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/platform_sst_audio.h`
Describes Intel SST audio platform data: task IDs, device/pipe IDs, stream-map records, DSP memory/resource metadata, IPC layout, and platform descriptors. Integration role: platform-data ABI for SST audio drivers on Merrifield-like systems. Risk: enums and struct layouts are firmware-facing identifiers; comments indicate values come from DSP specs.

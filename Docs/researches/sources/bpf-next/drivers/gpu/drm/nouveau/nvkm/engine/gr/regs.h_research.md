# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/regs.h

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/regs.h`
Purpose/integration: centralized register/bitfield map for legacy through NV50-era GR engines. Important symbols: hundreds of `NVxx_PGRAPH_*` addresses and bit definitions, including interrupt bits, context-switch control, tile/zcomp registers, RDI/pipe registers, and status flags like `NV40_PGRAPH_STATUS_SYNC_STALL`. Risk/study note: this header is effectively the MMIO ABI for the GR code shown; aliases across generations share addresses, so misuse of a macro can silently affect multiple implementations.

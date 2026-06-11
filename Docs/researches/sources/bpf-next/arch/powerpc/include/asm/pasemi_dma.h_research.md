# Research: sources/bpf-next/arch/powerpc/include/asm/pasemi_dma.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pasemi_dma.h`
- Purpose: full register/descriptor definition header for the PA Semi DMA engine.
- Important symbols/config: status/register layouts, per-channel register offsets/bitfields, descriptor format macros for TX/RX/copy/function/control descriptors, `enum pasemi_dmachan_type`, `struct pasemi_dmachan`, and allocation/control prototypes.
- Dependencies/integration: used by PASemi Ethernet/function/security drivers and platform DMA support code. It is effectively the hardware programming model in header form.
- Risks/study notes: descriptor encodings are dense and hardware-facing; field macros assume exact bit positions and 64-bit descriptor words, so endianness/packing bugs would be severe.

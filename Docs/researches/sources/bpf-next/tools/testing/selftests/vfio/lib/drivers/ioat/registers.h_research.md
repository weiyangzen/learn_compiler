# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/drivers/ioat/registers.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/drivers/ioat/registers.h`
Purpose: MMIO/register constant header for IOAT devices. Important content: PCI offsets, channel control/status bits, descriptor-chain registers, error masks, interrupt control, transfer-cap encodings, and command values like `IOAT_CHANCMD_RESET` / `SUSPEND`. Integration role: backing constant set for `ioat.c` register access. Risks/study notes: very hardware-specific; mistakes here would manifest as hangs in reset/wait loops or silent DMA misprogramming.

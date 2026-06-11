# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/drivers/ioat/ioat.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/drivers/ioat/ioat.c`
Purpose: VFIO selftests driver backend for Intel IOAT DMA hardware. Important symbols: `ioat_probe()` matches `PCI_DEVICE_ID_INTEL_IOAT_SKX` and versions `3.2/3.3`; `ioat_init()` resets channel, enables MSI-X vector control, and records device limits; `__ioat_memcpy_start()` programs one self-linked descriptor and starts repeated DMA copies; `ioat_memcpy_wait()` spins until DONE or HALTED and resets on error. Integration role: alternate hardware backend implementing the same generic driver contract as DSA. Risks/study notes: only one descriptor is used and `count` is expressed through the channel DMA count register, so semantics depend tightly on IOAT repeated-descriptor behavior.

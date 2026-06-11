# Research: sources/bpf-next/include/uapi/linux/spi/spi.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/spi/spi.h`
Purpose: defines SPI mode/feature bit flags visible to userspace. Important symbols: `SPI_CPHA`, `SPI_CPOL`, `SPI_MODE_0..3`, extended bus-width and idle-state flags, and `SPI_MODE_USER_MASK`; depends on `<linux/const.h>` for `_BITUL()`. Integration role: shared bitfield vocabulary for spidev ioctls and other userspace SPI APIs. Risks/study: comments explicitly tie this mask to a kernel-side non-overlapping mask, so adding bits is ABI-sensitive and index ordering matters.

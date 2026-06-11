# Research: sources/bpf-next/include/uapi/linux/spi/spidev.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/spi/spidev.h`
Purpose: spidev userspace `ioctl()` ABI. Key items: `struct spi_ioc_transfer`, `SPI_IOC_MESSAGE(N)`/`SPI_MSGSIZE(N)`, and mode/LSB/bits-per-word/max-speed ioctls, with dependencies on `<linux/types.h>`, `<linux/ioctl.h>`, and `<linux/spi/spi.h>`. Integration role: lets userspace submit one or more full/half-duplex SPI transfers with per-transfer overrides. Risks/study: struct is intentionally fixed-layout across 32/64-bit userspace via `__u64` pointers, `SPI_IOC_MESSAGE` size encoding can truncate to 0 if oversized, and callers should zero unused fields for forward compatibility.

# Research: sources/bpf-next/drivers/net/can/m_can/tcan4x5x.h

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/m_can/tcan4x5x.h`
Purpose: private shared header for TCAN4x5x transport pieces. Key contents are the packed SPI command/header structs, aligned transfer buffers, `struct tcan4x5x_priv` embedding `m_can_classdev`, GPIO/regulator/regmap members, and `tcan4x5x_spi_cmd_set_len()`. Integration role: provides the transport-private state consumed by both TCAN source files. Risk/study note: buffer sizing and packing are ABI-relevant for SPI transactions, so this header is central when validating protocol changes.

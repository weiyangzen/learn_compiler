# Research: sources/bpf-next/include/linux/greybus/greybus_protocols.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/greybus_protocols.h`
- Purpose: master protocol ABI header for Greybus operation types, status codes, and packed request/response payloads across many protocols.
- Important symbols/config: common `struct gb_operation_msg_hdr`; generic request types; large protocol families including control, APBridge, firmware download/management, authentication, bootrom, power supply, HID, I2C, GPIO, PWM, SPI, SVC, RAW, UART, loopback, SDIO, camera, lights, audio, and log. Most commands are represented as `GB_*_TYPE_*` constants plus packed payload structs.
- Dependencies/integration: consumed by connection/operation/control/SVC layers and by individual protocol drivers. Protocol IDs align with `greybus_manifest.h`.
- Risks: this file is effectively wire ABI; opcodes, bit definitions, field widths, endianness, and zero-length/flexible arrays must stay stable. Mixed request/response conventions and protocol-specific status codes require careful matching.
- Study notes: because the header centralizes many protocols, it is best studied as a registry of on-wire contracts rather than as algorithmic code.

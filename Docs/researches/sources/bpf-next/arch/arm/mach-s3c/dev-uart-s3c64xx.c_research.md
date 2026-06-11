# Research: sources/bpf-next/arch/arm/mach-s3c/dev-uart-s3c64xx.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/dev-uart-s3c64xx.c`
Defines UART resource tables for four S3C64xx UARTs and exports them as `s3c64xx_uart_resources[]` for legacy registration code. This file is purely resource metadata, but it is part of the platform-device ABI consumed by `init.c`.

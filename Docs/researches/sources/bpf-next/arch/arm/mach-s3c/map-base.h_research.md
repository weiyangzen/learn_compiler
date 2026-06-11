# Research: sources/bpf-next/arch/arm/mach-s3c/map-base.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/map-base.h`
- Purpose: base virtual-address layout for Samsung platform static mappings rooted at `S3C_ADDR_BASE` (`0xF6000000`); defines `S3C_VA_IRQ`, `S3C_VA_SYS`, `S3C_VA_MEM`, `S3C_VA_TIMER`, `S3C_VA_WATCHDOG`, `S3C_VA_UART`, and `S3C_ADDR_CPU()`.
- Dependencies/integration: consumed by all register and map headers to build fixed VA macros. Risk: this is ABI-like for in-tree low-level code and assembly; moving these addresses would ripple through debug/sleep/early boot assumptions.

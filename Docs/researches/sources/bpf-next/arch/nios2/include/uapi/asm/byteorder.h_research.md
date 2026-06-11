# Research: sources/bpf-next/arch/nios2/include/uapi/asm/byteorder.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/uapi/asm/byteorder.h`
Purpose: declares Nios II as little-endian for userspace ABI. It simply includes `linux/byteorder/little_endian.h`, affecting UAPI structures and toolchains. Study note: endian assumption is ABI-critical.

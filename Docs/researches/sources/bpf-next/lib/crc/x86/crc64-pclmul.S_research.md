# Research: sources/bpf-next/lib/crc/x86/crc64-pclmul.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crc/x86/crc64-pclmul.S`
This is a thin instantiation layer over `crc-pclmul-template.S`, generating two 64-bit CRC backends: `crc64_msb` and `crc64_lsb`. The only important symbols are `DEFINE_CRC_PCLMUL_FUNCS(crc64_msb, 64, 0)` and `DEFINE_CRC_PCLMUL_FUNCS(crc64_lsb, 64, 1)`, so behavior lives mostly in the shared template. Integration role is binary-tooling/build generation of ISA-specific entry points, likely matched by declarations and dispatch in `crc64.h`. Risk is mostly indirect: any template contract change or macro mismatch breaks both variants at once.

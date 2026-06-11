# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_types.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_types.h`
ODM base types and compile-time environment setup. It defines endianness flags, `GET_ODM()`, `enum hal_status`, aliases `STA_INFO_T`/`PSTA_INFO_T`, and utility macros such as `READ_NEXT_PAIR`. Integration role: foundational typedef/macro layer for all ODM code. Study note: endian selection affects packed PHY-status interpretation and bitfield layout downstream.

# Research: sources/bpf-next/arch/mips/include/asm/fw/arc/hinv.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/fw/arc/hinv.h`
- Purpose: ARCS firmware hardware inventory/configuration type system and memory descriptor definitions.
- Important symbols/config: enums `CONFIGCLASS`, `CONFIGTYPE`, `IDENTIFIERFLAG`, `MEMORYTYPE`; `union key_u`; `COMPONENT`, `SYSTEMID`, `MEMORYDESCRIPTOR`, plus ABI-version constants.
- Dependencies/integration/risk: depends on ARC scalar types from `types.h`. Integration is firmware enumeration/parsing during boot. Risk is ABI-order differences under `_NT_PROM` and endianness-sensitive `union key_u` layout.

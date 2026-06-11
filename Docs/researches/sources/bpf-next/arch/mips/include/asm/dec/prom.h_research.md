# Research: sources/bpf-next/arch/mips/include/asm/dec/prom.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/prom.h`
- Purpose: DECstation PROM/REX firmware interface definitions, including legacy PMAX vectors and REX callback APIs.
- Important symbols/config: PROM entry vector macros, `prom_is_rex()`, REX callback indices, `memmap` type, function-pointer externs, 64-bit `call_o32` trampolines/macros, and firmware init helpers.
- Dependencies/integration/risk: depends on `addrspace.h` and config (`CONFIG_64BIT`, `CONFIG_CPU_R3000`). Integration is boot-time console, memory discovery, command line, and slot probing. Risk is ABI bridging: on 64-bit kernels PROM calls must go through helper shims because firmware uses O32 conventions.

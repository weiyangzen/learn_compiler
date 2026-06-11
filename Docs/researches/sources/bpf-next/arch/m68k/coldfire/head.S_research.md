# Research: sources/bpf-next/arch/m68k/coldfire/head.S

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/head.S`
Early ColdFire boot assembly: disables interrupts/cache, optionally sets MBAR/MMU, probes RAM size, relocates ROMFS, clears `.bss`, seeds machine-type globals, and jumps into `start_kernel`. Key items are the `GET_MEM_SIZE` macro variants, exported `_rambase/_ramend/_ramvec/_ramstart`, `PLATFORM_SETUP` hook, and MMU identity-map path; it depends on many config-time macros (`CONFIG_RAMSIZE`, `CONFIG_VECTORBASE`, `CACHE_MODE`, `ACR*`). Integration is the architecture reset vector path; risks are SoC-specific RAM-sizing heuristics, hard-coded memory assumptions, and very tight coupling to linker symbols and startup constants.

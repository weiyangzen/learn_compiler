# Research: sources/bpf-next/arch/mips/include/asm/cpu-type.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/cpu-type.h`
- Purpose: validates/normalizes probed `cputype` values against the kernel configuration and exposes `current_cpu_type()` / `boot_cpu_type()`.
- Important symbols/config: `__get_cpu_type()` is a config-gated `switch` over `enum cpu_type_enum` values; unsupported types fall into `unreachable()`.
- Dependencies/integration/risk: depends on `current_cpu_data`/`cpu_data[0]` and the CPU enum/constants from `cpu.h`. This is effectively a build-time whitelist: if probe code yields a type excluded by Kconfig, callers hit undefined territory through `unreachable()`. Study alongside CPU probe code.

# Research: sources/bpf-next/arch/mips/include/asm/fw/fw.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/fw/fw.h`
- Purpose: generic firmware argument/environment bridge used by multiple MIPS firmware implementations.
- Important symbols/config: global `fw_argc`, `_fw_argv`, `_fw_envp`, sign-extending `fw_argv()/fw_envp()` macros, and init/getenv/cmdline/console entrypoints.
- Dependencies/integration/risk: depends on firmware passing 32-bit pointers even on wider kernels, which is why the cast path is explicit. Integration is early boot before higher-level platform init.

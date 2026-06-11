# Research: sources/bpf-next/arch/arm64/kernel/vmcore_info.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vmcore_info.c`
Purpose: exports arm64-specific runtime constants into vmcoreinfo for crash analysis tools. `arch_crash_save_vmcoreinfo()` records memory-layout addresses, `kimage_voffset`, `PHYS_OFFSET`, live `TCR_EL1.T1SZ`, KASLR offset, and the kernel PAC mask when address authentication is supported. Dependencies are `vmcoreinfo_append_str()`, system register reads, and cpufeature/pointer-auth helpers. Risk: these strings are tooling-facing ABI, so names and formats matter as much as the values.

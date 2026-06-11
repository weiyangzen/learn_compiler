# Research: sources/bpf-next/arch/x86/virt/svm/cmdline.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/virt/svm/cmdline.c`
Purpose: parses `sev=` kernel command line options into `sev_cfg`. Important symbols: global `sev_cfg`, `init_sev_config()`, `__setup("sev=", ...)`. Dependencies: CPU feature checks, `cc_platform_clear()`, `setup_clear_cpu_cap()`. Integration role: early policy input for SEV/SNP host behavior. Risks/study notes: only `debug` and `nosnp` are recognized; `nosnp` is rejected under hypervisor contexts and otherwise clears both CPU cap and cc-platform attribute.

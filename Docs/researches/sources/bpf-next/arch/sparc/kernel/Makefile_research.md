# Research: sources/bpf-next/arch/sparc/kernel/Makefile

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/Makefile`
Purpose: build manifest for `arch/sparc/kernel`. Important symbols/config: `CPPFLAGS_vmlinux.lds`, `obj-y`/`obj-$(CONFIG_*)` selections for 32-bit vs 64-bit code, LDOM/VIO objects, perf/audit/compat pieces, and `CFLAGS_REMOVE_*` for ftrace exclusions. Integration/risk/study: this shows the subsystem graph; notably `adi_64.o`, `vio.o`, `ldc.o`, `chmc.o`, `audit.o`, and compat audit are all config-gated here.

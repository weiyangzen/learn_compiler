# Research: sources/bpf-next/arch/powerpc/kernel/prom_init_check.sh

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/prom_init_check.sh`
Purpose: post-build guardrail for `prom_init.o`, ensuring early boot code does not accumulate unexpected external references or writable sections outside its constrained model.

Important symbols/configuration: computes a symbol whitelist, with special handling for KASAN-renamed memintrinsics; rejects undefined symbols not in `WHITELIST`; also rejects non-empty `.data`, `.bss`, and `.init.data` sections in `prom_init.o`.

Dependencies/integration: invoked by the build system with `nm` and `objdump`; enforces the design assumptions documented in `prom_init.c`.

Risks: whitelist drift can block valid changes or, if loosened carelessly, allow boot-time coupling regressions; section checks are coarse but intentional.

Study notes: this script explains many coding patterns in `prom_init.c`, especially local helper duplication and `.prominit` section discipline.

# Research: sources/bpf-next/arch/powerpc/platforms/44x/cpm.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/cpm.c`
Purpose: 4xx clock/power-management driver handling idle modes, optional doze sysfs control, and suspend/standby using CPM DCR registers.
Key symbols/config: `struct cpm`, idle modes `wait/doze`, `cpm_set()`, `cpm_idle_wait()`, `cpm_idle_sleep()`, sysfs `idle` attribute, suspend ops, `powersave=off` boot param.
Dependencies/integration: depends on OF `ibm,cpm` node/DCR resources, hooks `ppc_md.power_save`, and conditionally registers suspend ops.
Risks/study notes: behavior is heavily DT-driven (`unused-units`, `idle-doze`, `standby`, `suspend`); DCR register order differs across SoCs and is inferred from `er-offset`, so bad DT data would break power management.

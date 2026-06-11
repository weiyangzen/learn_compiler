# Research: sources/bpf-next/arch/sparc/kernel/hvcalls.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/hvcalls.S`
Purpose: assembly wrappers for Sun4v hypervisor trap calls. Important symbols: dozens of exported entry points such as `sun4v_intr_*`, `sun4v_cpu_*`, `sun4v_get_version`, `sun4v_set_version`, `sun4v_ldc_*`, `sun4v_vintr_*`, `sun4v_svc_*`, `sun4v_reboot_data_set`, `sun4v_ccb_*`. Dependencies: hypervisor trap numbers/macros from `<asm/hypervisor.h>`, calling-convention knowledge for return registers and output stores. Integration role: thin ABI layer converting C calls into `ta HV_*_TRAP` or fast-trap invocations, sometimes copying returned secondary values into caller-provided memory. Risks/study notes: these wrappers encode the effective kernel-hypervisor ABI; several functions repurpose `%o1..%o5` carefully, so signature mismatches would be catastrophic.

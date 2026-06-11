# Research: sources/bpf-next/arch/powerpc/kernel/ima_arch.c

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ima_arch.c`
Purpose: arch-specific IMA policy selection based on PowerPC secure boot and trusted boot state. Important symbols are the static rule arrays `secure_rules`, `trusted_rules`, `secure_and_trusted_rules`, and `arch_get_ima_policy()`; `CONFIG_MODULE_SIG` suppresses duplicate module appraisal rules, and secure-boot path also calls `set_module_sig_enforced()`. Integration is straightforward with IMA policy loading and secure-boot helpers from `asm/secure_boot.h`; main study point is policy composition rather than control flow, especially how module appraisal vs measurement changes across secure/trusted combinations.

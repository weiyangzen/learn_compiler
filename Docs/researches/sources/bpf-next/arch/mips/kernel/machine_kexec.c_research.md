# Research: sources/bpf-next/arch/mips/kernel/machine_kexec.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/machine_kexec.c`
Purpose: MIPS machine-specific kexec/kdump prepare, shutdown, SMP stop, and reboot trampoline handling.

Key symbols/configuration: `machine_kexec_prepare()`, `machine_shutdown()`, `machine_kexec()`, `kexec_reboot()`, optional hooks `_machine_kexec_*`, and SMP helpers like `kexec_shutdown_secondary()`/`kexec_nonboot_cpu_jump()`. `CONFIG_UHI_BOOT` adds DTB scanning via `_machine_kexec_prepare`.

Dependencies/integration: depends on generic kexec image structures, relocation blob symbols (`relocate_new_kernel`), cache flushing, CPU online bookkeeping, and SMP coordination through `atomic_t kexec_ready_to_reboot`.

Risks/study notes: this file rewrites the kexec indirection list in place from physical to directly accessible virtual addresses. SMP ordering is delicate: secondaries spin until the boot CPU publishes reboot code and then jump into relocated wait/reboot code.

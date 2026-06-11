# Research: sources/bpf-next/arch/mips/include/asm/kexec.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/kexec.h`
MIPS kexec/crash-kernel arch header. It defines broad memory limits, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, `MAX_NOTE_BYTES`, and `crash_setup_regs()`, plus externs for machine hooks, SMP coordination buffers, and reboot/jump helpers under `CONFIG_KEXEC_CORE`. Dependencies include `asm/stacktrace.h` for `prepare_frametrace()` and whatever provides `memcpy`; integration-wise it bridges generic kexec code to MIPS-specific register capture and machine shutdown paths. Risks/study notes: control-page sizing reserves board-specific slack, and behavior is heavily config- and platform-hook-driven.

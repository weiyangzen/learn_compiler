# Research: sources/bpf-next/arch/x86/kernel/kprobes/common.h

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kprobes/common.h`
- Purpose: shared x86 kprobes/optprobes declarations plus arch-specific register-save assembly strings used by out-of-line templates.
- Key symbols/config: `SAVE_REGS_STRING`, `RESTORE_REGS_STRING`, declarations for `can_boost()`, `recover_probed_instruction()`, `__copy_instruction()`, `synthesize_reljump()`, `synthesize_relcall()`, and optprobe hooks gated by `CONFIG_OPTPROBES`.
- Dependencies/integration: consumed by `core.c`, `opt.c`, and ftrace/assembly templates; uses x86 frame and instruction-decoder headers.
- Risks/study notes: the save/restore macros intentionally skip selected pt_regs slots and differ heavily between 32-bit and 64-bit layouts; optprobe helpers degrade to stubs when optimization is disabled.

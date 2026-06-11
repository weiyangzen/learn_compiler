# Research: sources/bpf-next/arch/arm64/include/asm/kexec.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kexec.h`
- Purpose: arm64 kexec/crashdump ABI surface, defining address limits, register capture, and arm64-specific `kimage` state for normal and file-based kexec.
- Key symbols/config: `KEXEC_*_MEMORY_LIMIT` are all unlimited on arm64, `KEXEC_ARCH` is `KEXEC_ARCH_AARCH64`, and `crash_setup_regs()` either copies `oldregs` or snapshots GPRs/PSTATE/PC via inline asm; `struct kimage_arch` carries DTB, relocation, EL2 vectors, TTBRs, and offset/T0SZ state.
- Integration/risk/study: conditional exports hinge on `CONFIG_CRASH_DUMP`, `CONFIG_HIBERNATION`, `CONFIG_KEXEC_CORE`, `CONFIG_KEXEC_FILE`; the inline asm hardcodes `pt_regs` layout assumptions, so register-format drift would break panic-kernel handoff.

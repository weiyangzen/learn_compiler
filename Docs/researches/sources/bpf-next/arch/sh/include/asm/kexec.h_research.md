# Research: sources/bpf-next/arch/sh/include/asm/kexec.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/kexec.h`
- Purpose/key symbols: SH kexec constants and crash register capture. Defines source/destination/control memory limits, architecture ID, and `crash_setup_regs()` which either copies or samples full register state inline.
- Dependencies/integration/risks: Depends on `pt_regs`, memcpy, `_THIS_IP_`, and `CONFIG_KEXEC_CORE`; integrates crash dump handoff. Risk is ABI sensitivity of exact register capture order and the assumption that direct inline sampling is safe when `oldregs` is absent.

# Research: sources/bpf-next/arch/x86/entry/entry_64_compat.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/entry_64_compat.S`
- Purpose and key symbols: 64-bit-kernel compat entry assembly for 32-bit `SYSENTER`, 32-bit `SYSCALL`, and `int $0x80`; main paths are `entry_SYSENTER_compat`, `entry_SYSCALL_compat`, `sysret32_from_system_call`, and `int80_emulation`.
- Dependencies, integration, risks, study notes: feeds into `do_SYSENTER_32`, `do_fast_syscall_32`, and `do_int80_emulation`; coordinates with vDSO landing pads and uses mitigations (`IBRS`, branch-history clearing) before C entry; risks are register/flag fixups (`IF`, `NT`, `AC`, `TF`), delayed CR3 switch on return, and strict SYSRETL/SYSEXIT state validation.

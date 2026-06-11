# Research: sources/bpf-next/arch/x86/kernel/vmlinux.lds.S

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/vmlinux.lds.S`
Purpose: x86 kernel linker script defining load addresses, section ordering, alignment, runtime-discard policy, ORC placement, mitigation metadata sections, and build-time layout assertions.

- Important symbols/sections: `_text`, `_etext`, `_sdata`, `_edata`, `__init_begin/end`, `__bss_start/stop`, `__end_of_kernel_reserve`, `__brk_base/limit`, `ORC_UNWIND_TABLE`, `PERCPU_SECTION`, mitigation site arrays, special `BSS_DECRYPTED`/`KEXEC_RELOCATE_KERNEL`.
- Configuration control: heavy use of `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_AMD_MEM_ENCRYPT`, `CONFIG_KEXEC_CORE`, `CONFIG_MITIGATION_*`, `CONFIG_X86_KERNEL_IBT`, `CONFIG_FINEIBT`, `CONFIG_COMPILE_TEST`, and more.
- Dependencies: generic linker macros from `asm-generic/vmlinux.lds.h`, x86-specific offsets/page constants, ORC lookup headers, mitigation thunk symbols, and exported startup note symbols.
- Integration role: establishes kernel binary ABI/layout for boot, alternatives patching, unwinding, percpu placement, crash tooling, and memory reservation logic.
- Risks: layout/alignment bugs here are catastrophic; assertions guard large-page alignment, thunk aliasing, image size, and unexpected relocation-producing sections like `.got`/`.plt`.
- Study notes: treat it as policy, not just placement. The comments explain why many sections exist, especially around runtime patching, memory encryption, and unwinder metadata.

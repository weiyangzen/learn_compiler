# Research: sources/bpf-next/arch/x86/entry/vsyscall/vsyscall_emu_64.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vsyscall/vsyscall_emu_64.S`
- Purpose and key symbols: defines the actual 4KB `__vsyscall_page` object with three fixed-offset stubs for `gettimeofday`, `time`, and `getcpu`, each doing `mov $__NR_*, %rax; syscall; ret`.
- Dependencies, integration, risks, study notes: mapped by `map_vsyscall()` only in emulation mode and relied on by the C emulator’s address decoding (`1024`-byte spacing); layout is ABI, not just implementation detail.

# Research: sources/bpf-next/arch/loongarch/include/asm/unistd.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/unistd.h`
- Purpose/keys: includes uapi syscall numbers and sets arch wants flags like `__ARCH_WANT_SYS_CLONE` and `__ARCH_WANT_MEMFD_SECRET`.
- Deps/role: kernel-side syscall feature selection surface.
- Risks/notes: syscall count is just `__NR_syscalls`; real numbering is delegated to generated uapi headers.

# Research: sources/bpf-next/arch/parisc/kernel/sys_parisc.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/sys_parisc.c`
- Purpose/integration: PA-RISC syscall wrappers and mmap-layout policy, mainly for ABI quirks, shared-memory color alignment, stack-limit handling, split 64-bit arguments on 32-bit ABIs, and compatibility shims for legacy flag values.
- Key symbols/deps/risks/study notes: `arch_get_unmapped_area*_common()`, `mmap_upper_limit()`, `sys_mmap*()`, `parisc_*64` wrappers, `parisc_personality()`, `FIX_O_NONBLOCK()`, `parisc_madvise()` depend on MM internals, `rlimit`, compat state, and syscall core helpers. Good study targets are the color-alignment logic and the legacy ABI translation wrappers; visible risks are long-lived compatibility shims with “remove later” comments and policy that differs by `USER_WIDE_MODE`.

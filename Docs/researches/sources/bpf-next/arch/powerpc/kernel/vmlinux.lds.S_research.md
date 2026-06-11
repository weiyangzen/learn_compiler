# Research: sources/bpf-next/arch/powerpc/kernel/vmlinux.lds.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vmlinux.lds.S`
- Purpose: top-level PowerPC kernel linker script controlling section order, fixup tables, RO/RW boundaries, embedded trampolines, init/discard layout, and exported linker symbols.
- Important symbols/config: places fixed-head vectors, main `.text`, `.tramp.ftrace.*`, feature-fixup sections, soft-mask/restart tables, optional `.opd`, relocations for relocatable kernels, init/end boundaries, and many architecture-specific fixup arrays. `STRICT_ALIGN_SIZE` and `__srwx_boundary` enforce section-protection transitions.
- Integration/risk/study notes: many files in this subset rely on exact linker symbols from here: ftrace trampolines, `__exittext_*`, fixup ranges for vDSO and CPU features, and crash/kexec properties. This is the primary binary-layout source for the PowerPC kernel image.

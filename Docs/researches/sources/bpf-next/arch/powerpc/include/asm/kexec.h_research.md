# Research: sources/bpf-next/arch/powerpc/include/asm/kexec.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kexec.h`
Primary PowerPC kexec/kdump interface header, defining memory limits, architecture ID, state flags, crash helpers, and many config-gated entry points for `KEXEC_CORE`, `KEXEC_FILE`, `CRASH_DUMP`, `CRASH_RESERVE`, and `CRASH_HOTPLUG`. Core symbols include `KEXEC_*_MEMORY_LIMIT`, `KEXEC_ARCH`, `struct kimage_arch`, `relocate_new_kernel()`, crash IPI/shutdown registration, purgatory/FDT setup helpers, and crashkernel reservation helpers. Dependencies include `asm/reg.h`, `struct kimage`, `struct pt_regs`, `struct crash_mem`, and optionally `asm/book3s/64/kexec.h`; integration role is to bridge generic kexec infrastructure with PPC relocation, FDT mutation, crash capture, and platform reservation rules. Risk/study note: this header is heavily stubbed under config guards, so callers must understand which features degrade to no-ops and which symbols are macro-renamed hooks expected by generic code.

# Research: sources/bpf-next/arch/arm64/kernel/vmlinux.lds.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vmlinux.lds.S`
Purpose: main arm64 kernel linker script controlling binary layout. It defines head/text/rodata/idmap/init/data/bss/percpu/MMU-off sections, optional KVM EL2 sections, unwind/relocation tables, reserved page tables, PE/COFF padding, and many assertions covering size/alignment invariants for hyp text, idmap text, trampolines, kexec, hibernation, and page-table offsets. Dependencies are numerous arch and generic linker macros (`hyp_image.h`, `image.h`, `vmlinux.lds.h`, page-table constants, config flags). Risks are binary-critical: section ordering and alignment affect boot, relocation, EL2 mappings, crash tooling, and image format compatibility, and assertion coverage is necessary but not complete.

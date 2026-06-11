# Research: sources/bpf-next/arch/powerpc/Kconfig.debug

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/Kconfig.debug`
PowerPC-specific debug and test configuration menu. It defines `PPC_WERROR` override behavior, stack trace depth, hypervisor/emulation stats, code patching selftests, jump-label feature debugging, xmon options, early debug console selection, fault injection, and arch-specific debug offsets like `KASAN_SHADOW_OFFSET`.

Dependencies are generic debug subsystems plus PowerPC platform capabilities. Integration role: centralizes arch debug instrumentation and early-boot console choices. Study note: several early-debug choices explicitly warn they can make a kernel unbootable on mismatched hardware.

# Research: sources/bpf-next/arch/arm64/Makefile

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/Makefile`
Purpose: primary arm64 Kbuild logic for toolchain flags, linker behavior, image targets, and prepare-time generated artifacts. Important symbols/config are `LDFLAGS_vmlinux`, `KBUILD_{C,A,RUST}FLAGS`, toolchain probes like `cc_has_k_constraint`, BTI/PAC/Shadow Call Stack/endianness/KASAN/ftrace conditionals, and the `vdso_prepare`/`stack_protector_prepare` hooks; it integrates the architecture with generic Kbuild and boot image production, and the main risks are config-sensitive ABI/codegen shifts, toolchain-version drift, and subtle prepare-order dependencies.

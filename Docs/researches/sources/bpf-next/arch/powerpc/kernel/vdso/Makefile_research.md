# Research: sources/bpf-next/arch/powerpc/kernel/vdso/Makefile

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/Makefile`
- Purpose: builds 32-bit and 64-bit PowerPC vDSO shared objects, C wrappers, linker scripts, and generated offset headers.
- Important symbols/config: `obj-vdso32/64`, custom compile/link rules, `VDSOCC`, `CC32FLAGSREMOVE`, `ldflags-y`, and generation of `include/generated/vdso{32,64}-offsets.h` via helper scripts. It conditionally injects generic `c-gettimeofday-y`/`c-getrandom-y` sources and works around Go/r30 and clang 32-bit flag issues.
- Integration/risk/study notes: vDSO builds deliberately strip many kernel build flags (`ftrace`, stack protector, latent entropy, some clang defines) because user ABI blobs must be tiny and toolchain-compatible. This file is the build contract for all `vdso/*.S` and `vget*` objects.

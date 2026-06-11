# Research: sources/bpf-next/arch/arm64/kernel/vdso/Makefile

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso/Makefile`
Purpose: Kbuild recipe for the 64-bit arm64 vDSO. Important configuration is the object list (`vgettimeofday.o`, `note.o`, `sigreturn.o`, `vgetrandom.o`, `vgetrandom-chacha.o`), shared-link flags including optional BTI (`-z force-bti`), removal of kernel-wide instrumentation/hardening flags that do not fit vDSO code, and generation of `include/generated/vdso-offsets.h` via `gen_vdso_offsets.sh`. Dependencies are `lib/vdso/Makefile.include`, linker behavior, optional `c-gettimeofday-y`/`c-getrandom-y` injected headers, and the generated linker script. Risks: the vDSO build uses a custom flag set and tiny code model, so mismatches with kernel-wide assumptions can produce subtle runtime ABI issues without obvious source errors.

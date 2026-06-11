# Research: sources/bpf-next/arch/x86/entry/vdso/vdso32/fake_32bit_build.h

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/fake_32bit_build.h`
- Purpose and key symbols: preprocessor shim that rewrites selected config macros so 32-bit vDSO code can be built while compiling inside a 64-bit kernel tree; defines `BUILD_VDSO32_64`.
- Dependencies, integration, risks, study notes: included only by the 32-bit vDSO build on x86_64; this is build-environment surgery, so hidden assumptions about config macros can easily leak into shared code.

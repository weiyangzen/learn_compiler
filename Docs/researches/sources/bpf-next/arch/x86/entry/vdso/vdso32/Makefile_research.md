# Research: sources/bpf-next/arch/x86/entry/vdso/vdso32/Makefile

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/Makefile`
- Purpose and key symbols: build recipe for the 32-bit vDSO image `linux-gate.so.1`; object list includes note/time/getcpu/system-call/sigreturn pieces, with `-m32` and `BUILD_VDSO32` flags.
- Dependencies, integration, risks, study notes: includes the shared vDSO make fragment and, on x86_64, injects `fake_32bit_build.h` to emulate 32-bit kernel config; build-flag correctness is the main concern because ABI and structure sizes depend on it.

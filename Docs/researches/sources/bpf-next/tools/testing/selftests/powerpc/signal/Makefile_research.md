# Research: sources/bpf-next/tools/testing/selftests/powerpc/signal/Makefile

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/signal/Makefile`
Purpose: build manifest for signal-related PowerPC selftests. Important configuration: generates multiple signal binaries, adds `-mhtm` to `signal_tm`, `-pthread -m64` to `sigfuz`, globally enables `-maltivec`, and depends on `signal.S` for several tests. Integration role: brings signal/TM interaction tests into kselftest with correct ISA flags. Risks/study notes: mixing TM, Altivec, and 64-bit-only builds means target support matters; failures can be toolchain-capability related, not only kernel bugs.

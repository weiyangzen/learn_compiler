# Research: sources/bpf-next/tools/testing/selftests/kexec/Makefile

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kexec/Makefile`
- Purpose: conditional build/run rules for kexec-related selftests.
- Important symbols/config: filters supported arch set to `x86` and `ppc64le`, enables shell tests `test_kexec_load.sh` and `test_kexec_file_load.sh`, conditionally adds `test_kexec_jump.sh` and binary `test_kexec_jump` only for 64-bit x86.
- Dependencies: `../../../scripts/Makefile.arch`, `../lib.mk`.
- Integration role: gates test availability on architecture and bitness.
- Risks: entire directory is inert on unsupported architectures because `include ../lib.mk` sits inside the architecture guard.
- Study notes: `ARCH_PROCESSED` normalization is central to understanding which tests exist.

# Research: sources/bpf-next/lib/crypto/Makefile

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/Makefile`
Build orchestration for the crypto library objects, mapping Kconfig symbols to object lists and generating some assembly from Perl sources. Key mechanisms are `obj-$(CONFIG_...)`, per-library composite objects like `libaes-y`, arch-conditioned additions, and several `perlasm` rules that emit `.S` files for PPC, ARM, ARM64, MIPS, RISC-V, and x86 sources. It also carries special build hygiene such as `OBJECT_FILES_NON_STANDARD_*`, `GCOV_PROFILE_* := n`, KASAN disables, arch-specific flags, and unconditional `clean-files`. Study note: this file is the integration map for everything below; risks are generated-source drift, arch object ordering assumptions, and fallback/arch object combinations differing from Kconfig intent.

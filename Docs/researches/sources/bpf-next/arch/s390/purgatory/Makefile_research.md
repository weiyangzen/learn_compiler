# Research: sources/bpf-next/arch/s390/purgatory/Makefile

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/purgatory/Makefile`
Build recipe for the s390 kexec purgatory blob. It builds a freestanding relocatable image from `head.o`, `purgatory.o`, `string.o`, `sha256.o`, and `mem.o`, links both `purgatory` and a non-`-r` `purgatory.chk`, then `objcopy`s a stripped `purgatory.ro`; dependencies pull SHA-256 and `mem.S` from other tree locations. Integration role is generating the embedded binary consumed by `kexec-purgatory.S`; risks are toolchain-flag sensitivity and unresolved-symbol detection relying on the extra `.chk` link.

# Research: sources/bpf-next/arch/mips/tools/loongson3-llsc-check.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/tools/loongson3-llsc-check.c`
- Purpose/integration: host-side static verifier for Loongson 3 LL/SC loops in `vmlinux`, enforcing sync-before-LL and safe branch targets.
- Key symbols/deps: instruction classifiers `is_ll`, `is_sc`, `is_sync`, `is_branch`; loop checker `check_ll()`; section scanner `check_code()`; ELF mmap/section walk in `main()`.
- Risks/study notes: it only accepts little-endian 64-bit ELF images. Branches that leave an LL/SC loop must land on a `sync`, preventing speculative accesses outside the intended retry loop.

# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/Kbuild

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/Kbuild`
- Purpose/keys: exports generated syscall headers `unistd_32.h` and `unistd_64.h` into uapi build.
- Deps/role: packaging/build metadata for userspace-visible syscall numbers.
- Risks/notes: small but required for header installation completeness.

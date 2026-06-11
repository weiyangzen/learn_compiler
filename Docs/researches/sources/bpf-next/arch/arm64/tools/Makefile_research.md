# Research: sources/bpf-next/arch/arm64/tools/Makefile

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/tools/Makefile`
- Purpose: generates internal ARM64 headers under `arch/$(ARCH)/include/generated/asm`.
- Key symbols: `kapi-hdrs-y`, `kapi` target, rules for `cpucap-defs.h`, `kernel-hwcap.h`, `sysreg-defs.h`.
- Dependencies/integration: feeds generated kernel-private headers into the ARM64 build; uses AWK and shell generator scripts.
- Risks: generation depends on source table formats remaining stable.
- Study notes: this file is just plumbing; semantics live in the generators.

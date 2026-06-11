# Research: sources/bpf-next/arch/arm64/lib/insn.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/insn.c`
Large instruction encode/decode library for AArch64/AArch32 helpers used by kprobes, patching, and low-level code generation. It covers immediate/register field extraction, branch/load/store/arithmetic/logical/system/barrier instruction synthesis, logical-immediate encoding, and branch-offset rewrites; dependencies are `asm/insn.h`, debug/kprobe headers, and Arm encoding rules. Biggest risks are silent architectural constraints embedded in validation paths and many `AARCH64_BREAK_FAULT` failure sentinels; study by grouping functions around one encoding family at a time.

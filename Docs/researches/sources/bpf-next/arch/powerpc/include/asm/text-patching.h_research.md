# Research: sources/bpf-next/arch/powerpc/include/asm/text-patching.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/text-patching.h`
Purpose: central inline API for runtime instruction/data patching, branch synthesis, branch analysis, and ABI-aware function entry normalization. Important symbols: `create_branch()`, `patch_instruction()`, `patch_branch()`, `ppc_function_entry()`, `ppc_kallsyms_lookup_name()`, ABIv1/v2 TOC-entry detection, and common opcodes like `PPC_INST_LD_TOC`. Dependencies/integration: uses PowerPC instruction helpers, kallsyms, branch opcode encodings, and config-specific ELF ABI rules; risk/study note: this is hot-path infrastructure for ftrace/livepatch/kprobes, so branch-range checks, alignment requirements, and local-vs-global entry handling are the key correctness points.

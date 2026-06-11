# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-powerpc.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-powerpc.c`
- Purpose/integration: PowerPC-specific annotation support does two jobs: classify branch/call/return mnemonics and identify arithmetic/load-store instructions from raw encodings for data-flow/type tracking.
- Important symbols/deps: `arithmetic_ops` and `load_store_ops` set `mem_ref`/`multi_regs`; `check_ppc_insn()` inspects `dl->raw.raw_insn` via `PPC_OP/PPC_21_30/PPC_22_30` and `bsearch()` tables; `update_insn_state_powerpc()` propagates register types for `mr`/OR-form moves when `HAVE_LIBDW_SUPPORT`; depends on `annotate-data.h`, `debug.h`, `disasm.h`.
- Risks/study notes: visible bug risk in `arithmetic__parse()` because `opcode = PPC_OP(...)` yields the major opcode, yet later compares that variable against XO-form constants like `234/232/202/200`; conditional-basic behavior is table-driven and only as good as those sorted opcode tables.

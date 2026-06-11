# Research: sources/bpf-next/tools/bpf/Makefile

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/Makefile`
- Purpose: top-level build script for standalone BPF userland tools `bpf_jit_disasm`, `bpf_dbg`, `bpf_asm`, plus delegated sub-builds for `bpftool` and `resolve_btfids`.
- Important configuration: computes `srctree` robustly for in-tree/out-of-tree builds; probes features through `tools/build/Makefile.feature`; conditionally adds `DISASM_FOUR_ARGS_SIGNATURE` and `DISASM_INIT_STYLED` for libbfd API compatibility.
- Build graph: bison/flex generate `bpf_exp.yacc.c` and `bpf_exp.lex.c`; `bpf_jit_disasm` links against `-lopcodes -lbfd -ldl`, `bpf_dbg` against `-lreadline`, `bpf_asm` against generated parser objects.
- Integration role: parent entrypoint for the classic BPF user tools suite under `tools/bpf/`.
- Risks/study notes: feature gating is crucial because multiple downstream binaries depend on unstable external APIs (`libbfd`, `opcodes`, readline); skipping feature checks for some targets avoids unnecessary dependency probing during clean-only workflows.

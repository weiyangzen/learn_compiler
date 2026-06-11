# Research: sources/bpftrace/src/ast/CMakeLists.txt

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/CMakeLists.txt`
Purpose: define AST/support libraries and link them against LLVM/Clang, util, stdlib, arch, BTF, debugfs, and tracefs. Important config: `ast_defs` vs `ast`; large pass list under `passes/**`; `SYSTEM_INCLUDE_PATHS` compile definition; separate static/shared LLVM/Clang linkage strategy. Dependencies/integration: this is the compiler front-end/middle-end build hub. Risks/study notes: static LLVM linkage uses nontrivial hacks (`unlink_transitive_dependency`) and broad component lists, so toolchain/version drift here is a significant build risk.

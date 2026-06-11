# Research: sources/bpftrace/tests/testprogs/CMakeLists.txt

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/CMakeLists.txt`
Purpose: central build script for executable test fixtures. Important configuration: accumulates debug-friendly `testprog_cflags`, conditionally adds frame-pointer flags, builds every C/C++ source as both PIE and non-PIE, special-cases `uprobe_nofp`, optionally builds Go and Rust fixtures, generates `false.bin` via `llvm-objcopy`, packages `archive.zip`, and creates stripped/separate-debug/split-DWARF artifacts plus `.dwp`. Dependencies/integration: requires `llvm-objcopy`, `zip`, and optionally `go`, `rustc`, `llvm-dwp`; links `usdt_lib*` with `usdt_tp`. Risks/study notes: this file defines most binary-layout scenarios the runtime tests depend on, so toolchain differences matter.

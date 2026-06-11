# Research: sources/elfutils/tests/run-nm-syms.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-nm-syms.sh`
Purpose: verifies `nm` symbol classification/formatting on curated 32-bit and 64-bit object files containing globals, locals, COMMON, TLS, weak, unique, undefined, and function symbols.

Important symbols/configuration: three format modes per file (`bsd`, `posix`, `sysv`); fixtures `testfilesyms32` and `testfilesyms64`; comments document the synthetic C source used to generate symbols like `NUM0`, `SYM8`, `FUN4`.

Dependencies/integration: depends on `src/nm` and two fixture objects. Integration role is symbol-table presentation correctness across word sizes and output modes.

Risks/study notes: this is strong ABI/binary-tooling coverage because type/class mapping is exact. The GNU unique object (`u`) and TLS cases are especially worth studying.

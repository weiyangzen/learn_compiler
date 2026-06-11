# Research: sources/binutils-gdb/Makefile.def

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/binutils-gdb/Makefile.def`
Purpose: AutoGen source for generating the top-level recursive build system, defining modules, recursive targets, propagated flags, and inter-module dependencies across the unified source tree. Important symbols/configuration: `build_modules`, `host_modules`, `target_modules`, per-module attributes (`bootstrap`, `no_install`, `missing`, `extra_configure_flags`, `module_srcdir`, `lib_path`), `recursive_targets`, `flags_to_pass`, dense `dependencies` rules, language check targets, and `bootstrap_stage` definitions. Dependencies/integration: this is central build orchestration metadata for binutils/GDB/GCC-style combined trees, coordinating configure/build/install ordering for tools, runtimes, simulators, libraries, and language environments. Risks/study notes: changes here affect global build graph generation, not just local make behavior; the dense dependency matrix encodes subtle ordering constraints (for example `gas` before `binutils/ld/gold`, `bfd` before `opcodes`, GDB/GDBserver dependence on `gnulib`/`gdbsupport`), so studying affected edges is essential before modifying module definitions.

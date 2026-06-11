# Research: sources/binutils-gdb/gdb/testsuite/lib/pdtrace.in

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/lib/pdtrace.in`
Purpose: portable shell implementation of a subset of DTrace tooling, generating either probe headers (`-h`) or ELF DOF objects (`-G`). Important symbols/config: tool variables (`NM`, `READELF`, `AS`, `STRIP`, etc.), probe collectors `f_collect_probes`/`f_collect_probes_args`, DOF builders `f_gen_dof_program`/`f_gen_dof_sect_header`, patcher `f_patch_objfile`, header generator `f_gen_header_file`. Dependencies/role: central binary-tooling script for USDT/static-probe tests, including object-file inspection, relocation parsing, ELF section rewriting, and probe-call patching. Risks/study notes: comments list strong limitations: one provider per `.d` file, x86/i386/x86_64 focus, fragile parsing assumptions, and black-magic stripping/patching behavior.

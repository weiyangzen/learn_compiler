# Research: sources/binutils-gdb/opcodes/Makefile.am

Source group: `group-000531-1783ae7ceaff`
Grouped report: `Docs/researches/groups/group-000531-1783ae7ceaff_research.md`

## `sources/binutils-gdb/opcodes/Makefile.am`
- Purpose: primary Automake source for building `libopcodes`, its install/noinstall variants, message catalog inputs, and many generated opcode/decoder sources.
- Important symbols/configuration: `SUBDIRS = . po`; `libopcodes.la`/`libopcodes.a`; architecture source inventories in `TARGET32_LIBOPCODES_CFILES`, `TARGET64_LIBOPCODES_CFILES`, `LIBOPCODES_CFILES`; conditional `INSTALL_LIBBFD`; generated-source rules for CGEN CPUs, AArch64 (`aarch64-gen`), i386 (`i386-gen`), IA-64 (`ia64-gen`), `opc2c`, `s390-mkopc`, and `z8kgen`; `MIPS_DEFS` and `@archdefs@` per-target compile tweaks.
- Dependencies/integration: heavily tied to `../bfd`, `../include`, `../cpu`, libtool, Automake, and optional maintainer tooling (`guile`, CGEN scripts, generated tables). `@...@` substitutions connect it to `configure`.
- Risks: visible build fragility includes the typo `$(srcdir)lm32-desc.h` (missing slash) in the LM32 generated-source prerequisite list, and `opc2c$(EXEEXT_FOR_BUILD): opc2c.o $(BUILD_LIBS_DEPS)` referencing `BUILD_LIBS_DEPS` while the file earlier defines `BUILD_LIB_DEPS`; both look like easy-to-miss build issues. The `stamp-lib` rule is explicitly a compatibility hack to copy `.libs/libopcodes.a` into the build dir.
- Study notes: this file is the best map of libopcodes architecture coverage and code-generation pathways; start with `libopcodes_la_*`, then the generator rules, then the maintainer-only CGEN section.

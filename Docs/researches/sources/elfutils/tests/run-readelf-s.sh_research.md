# Research: sources/elfutils/tests/run-readelf-s.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-s.sh`
Purpose: regression suite for `readelf -s` / `--syms` / `--elf-section -s` across full symbol tables, dynamic-only cases, split debug files, `.gnu_debugdata` mini-debuginfo, static binaries, and a relocation-corruption corner case. Important symbols/configuration are the inline golden files `testfile.dynsym.in`, `testfile.symtab.in`, `testfile.minsym.in`, heavy use of `testfiles`, `tempfiles`, `testrun_compare`, and option variants like `--symbols=.dynsym`, `--dyn-syms`, `--elf-section`, `-sW`. Dependencies are `${abs_top_builddir}/src/readelf` plus prebuilt fixtures documented in comments (`eu-strip`, `objcopy`, `nm`, `xz`, `ld.bfd` used to create them). Integration role: this is the broad symbol-table behavior contract for `readelf`, especially fallback from external debug data and mini-debuginfo. Risks/study notes: outputs hard-code section numbers, addresses, counts, and warning text, so fixture regeneration or linker/toolchain changes can break it; the `baxmin` case specifically guards against `find_aux_sym` damaging relocations.

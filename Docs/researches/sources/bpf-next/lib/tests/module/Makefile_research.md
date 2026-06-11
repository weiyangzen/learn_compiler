# Research: sources/bpf-next/lib/tests/module/Makefile

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/module/Makefile`
- Purpose: kbuild fragment for generating and compiling four kallsyms stress-test modules.
- Important symbols/config: `obj-$(CONFIG_TEST_KALLSYMS_[A-D])`, custom rule `quiet_cmd_gen_test_kallsyms`/`cmd_gen_test_kallsyms`, generated `targets += ... test_kallsyms_{a,b,c,d}.c`.
- Dependencies: generator script `$(src)/gen_test_kallsyms.sh`; config inputs `CONFIG_TEST_KALLSYMS_NUMSYMS` and `CONFIG_TEST_KALLSYMS_SCALE_FACTOR`.
- Integration role: each requested module source is auto-generated into `$(obj)` before compilation, so ABI/symbol volume is controlled by Kconfig rather than checked-in C.
- Risks/study notes: build output depends on shell script behavior and Kconfig values; missing or non-executable generator would break source generation rather than normal compilation.

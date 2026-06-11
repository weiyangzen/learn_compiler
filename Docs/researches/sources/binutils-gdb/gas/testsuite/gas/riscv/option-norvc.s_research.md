# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/option-norvc.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/option-norvc.s`
Purpose: tests that `.option norvc` disables compressed encodings without disabling non-compressed instructions from `c`/`zca`/`zcf`/`zcd`/`zcb`-family enabling. Important config is repeated switches among `.option rvc`, `.option arch, +...`, and `.option norvc`. Integration role is separation of compression-permission from ISA-availability; risk is conflating “compressed ISA present” with “assembler allowed to emit compressed forms.”

# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp8-bad.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp8-bad.s`
Byte-level negative corpus for AMX-FP8 families (`tdpbf8ps`, `tdpbhf8ps`, `tdphbf8ps`, `tdphf8ps`) enforcing distinct tile registers via `.insn`; role is encoding/semantic guardrails; risk is duplicate-TMM checks not being uniformly shared across mnemonics.

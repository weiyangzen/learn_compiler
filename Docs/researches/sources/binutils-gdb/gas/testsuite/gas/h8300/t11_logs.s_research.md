# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t11_logs.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t11_logs.s`
Large H8/300SX coverage file for unary logical/shift/rotate instructions (`not`, `shll/shlr`, `shal/shar`, `rot*`, `rotx*`) across byte/word/long sizes, fixed counts, immediate counts, and register-supplied counts from `_start`. Important configuration is `.h8300sx` plus the inline expected bytes; integration role is broad regression coverage of special shift-count encodings and memory/register forms, while risks are missing negative/count-boundary tests and high susceptibility to copy-paste mistakes.

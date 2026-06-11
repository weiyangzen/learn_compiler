# Research: sources/binutils-gdb/gas/testsuite/gas/i386/crx.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/crx.s`
Purpose: positive test for `%cr8` moves in AT&T, no-prefix, and Intel syntax. It checks register-to-register and register-from-register forms with `%eax/%edi`, integrating with 32-bit parser acceptance of the extended control register token. Risk is mode- or syntax-specific acceptance drift for `cr8`.

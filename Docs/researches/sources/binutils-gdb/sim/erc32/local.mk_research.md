# Research: sources/binutils-gdb/sim/erc32/local.mk

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/erc32/local.mk`
- Purpose: build/install rules for the ERC32 simulator variant.
- Important symbols/config: adds `READLINE_CFLAGS`; unconditionally adds `-DFAST_UART`; links `erc32.o`, `exec.o`, `float.o`, `func.o`, `help.o`, `interf.o` into `%D%/libsim.a`; builds both standalone `run` and `sis` aliases.
- Dependencies/integration: plugs this simulator into the shared `sim/Makefile.am` framework and common simulator objects.
- Risks: `FAST_UART` is a semantic choice, not just a performance tweak, and it changes UART timing/interrupt behavior relative to the slower path in `erc32.c`.
- Study notes: `%D%/modules.o` is explicitly overridden to avoid accidentally pulling the common `modules.c`.

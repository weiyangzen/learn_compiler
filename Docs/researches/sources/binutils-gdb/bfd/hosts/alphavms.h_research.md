# Research: sources/binutils-gdb/bfd/hosts/alphavms.h

Source group: `group-000138-fc4b3fd35d25`
Grouped report: `Docs/researches/groups/group-000138-fc4b3fd35d25_research.md`

## `sources/binutils-gdb/bfd/hosts/alphavms.h`
- Purpose: OpenVMS host support header providing system includes, portability fixes, and no-op internationalization macros.
- Important symbols/config:
  - Enforces include discipline with `#ifdef PACKAGE` / `#error`.
  - Includes `config.h`, `ansidecl.h`, VMS-specific headers, and helpers like `fopen-vms.h`.
  - Defines `NO_FCNTL 1` and a fallback `O_ACCMODE`.
  - Declares `getpagesize` and `stpcpy`.
  - Replaces gettext-family APIs with identity macros and defines `_` / `N_`.
- Dependencies:
  - Host OpenVMS C library/environment.
- Integration role:
  - Acts as a host-compatibility shim so the rest of BFD can compile in a VMS environment without normal GNU i18n/runtime assumptions.
- Risks:
  - This file deliberately short-circuits internationalization.
  - Host declarations and macro substitutions can mask missing libc features or behavior differences.
- Study notes:
  - Treat it as platform plumbing, not object-format logic.

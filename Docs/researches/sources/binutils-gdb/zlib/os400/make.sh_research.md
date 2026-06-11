# Research: sources/binutils-gdb/zlib/os400/make.sh

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/os400/make.sh`
- Purpose: IBM OS/400 build/install script replacing `make`; creates libraries, source files, modules, binding directories, and service programs from zlib sources.
- Important symbols/configuration: tunables at top (`TARGETLIB`, `STATBNDDIR`, `DYNBNDDIR`, `SRVPGM`, `IFSDIR`, `TGTCCSID`, `DEBUG`, `OPTIMIZE`, `TGTRLS`); helper functions `action_needed()`, `make_module()`, `db2_name()`, and `copy_hfile()`.
- Dependencies/integration: parses `treebuild.xml` to discover sources and header dependencies; uses OS/400 `system` commands like `CRTCMOD`, `CRTBNDDIR`, `CRTSRVPGM`, `CPY`, and `CRTDUPOBJ`; installs headers into both DB2 library members and IFS symlinks.
- Risks/study notes: heavily dependent on OS/400 command semantics and XML format stability; incremental rebuild logic depends on `treebuild.xml` dependency extraction via `sed`; header rewriting with `#pragma enum(int)` shows ABI adaptation for RPG/C interoperability.

# Research: sources/bcc/src/lua/bcc/run.lua

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/lua/bcc/run.lua`
- Purpose: CLI bootstrap for running Lua BCC scripts.
- Important symbols: option parsing for `--so-path`, `--llvm-debug`, `--verbose`, `--version`; script loading via `dofile`; final cleanup via `BPF.cleanup()` and `USDT.cleanup()`.
- Dependencies/config: depends on helper utilities, `bcc.bpf`, `bcc.usdt`, vendor `argparse`/`posix`, and global `arg`.
- Integration role: turns a Lua script into an executable tracing tool entrypoint.
- Risks: command contract is simple and global-state driven. Errors are caught with `xpcall`, but only non-`"interrupted!"` failures are reported.

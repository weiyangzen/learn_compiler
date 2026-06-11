# Research: sources/bpftool/src/cfg.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/src/cfg.h`
- Purpose: small public interface for the CFG dumper.
- Important symbols: `dump_xlated_cfg(struct dump_data *dd, void *buf, unsigned int len, bool opcodes, bool linum);`
- Dependencies: `xlated_dumper.h` for `struct dump_data` and `bool`.
- Integration role: lets other bpftool code request DOT CFG output without exposing `cfg.c` internals.
- Risks: minimal; correctness depends entirely on `cfg.c` and the caller providing instruction buffer/length in the expected format.
- Study notes: the header confirms the CFG feature is output-only; no reusable CFG object is exported.

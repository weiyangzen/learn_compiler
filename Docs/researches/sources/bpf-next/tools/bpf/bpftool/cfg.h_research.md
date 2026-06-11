# Research: sources/bpf-next/tools/bpf/bpftool/cfg.h

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpftool/cfg.h`
- Purpose: minimal public declaration for CFG dumping support.
- Important symbol: `dump_xlated_cfg(struct dump_data *dd, void *buf, unsigned int len, bool opcodes, bool linum)`.
- Dependencies: `xlated_dumper.h` for `struct dump_data` and shared formatting types.
- Integration role: small interface boundary allowing other bpftool modules to request DOT CFG output without exposing internal CFG structures.
- Risks/study notes: header is intentionally narrow; most behavior and invariants live entirely in `cfg.c`.

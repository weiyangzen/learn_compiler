# Research: sources/bcc/tools/bashreadline.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tools/bashreadline.py`
- Purpose: prints commands entered into interactive bash shells by uretprobing `readline`.
- Important symbols/configuration: `get_sym()` prefers `readline_internal_teardown` if present, else `readline`; BPF program reads the returned user string and filters `comm == "bash"`.
- Dependencies: `pyelftools.ELFFile`, `bcc.BPF`, `argparse`, perf buffers.
- Integration role: simple user-space tracing tool demonstrating uretprobe string capture and symbol fallback logic.
- Risks: symbol selection is heuristic and library-path dependent; default fallback between `/bin/bash` and a supplied shared library can be confusing.
- Study notes: compact example of `bpf_probe_read_user()` against `PT_REGS_RC(ctx)`.

# Research: sources/babeltrace/tests/plugins/src.ctf.fs/succeed/test_succeed_src_ctf.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.fs/succeed/test_succeed_src_ctf.py`
- Purpose/key symbols: Success-path tests for `src.ctf.fs`, covering generated traces, many canned trace fixtures, packet-end quirks, clock-offset merge behavior, and `force-clock-class-origin-unix-epoch`. `_find_expect_file()` handles version/MIP-specific golden files.
- Dependencies/integration: Uses generator binaries, `mctf` chunk generation, `sink.text.details`, dummy sink, and `bt2.AutoSourceComponentSpec`.
- Risks/study notes: This file doubles as a behavior catalog for `src.ctf.fs`: supported CTF/MIP combos, packet-end correction, metadata trailing-byte warnings, and multi-trace origin normalization.

# Research: sources/bpf-next/tools/lib/python/jobserver.py

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/python/jobserver.py`
Utility for cooperating with GNU make’s POSIX jobserver by claiming available tokens, exposing `PARALLELISM`, and running subprocesses without exceeding the parent build’s job budget. Important symbols are `JobserverExec.open/close/run`, MAKEFLAGS parsing, FIFO vs fd handling, and token return on exit; risks are subtle protocol breakage if descriptors are malformed or if writes back to the jobserver fail.

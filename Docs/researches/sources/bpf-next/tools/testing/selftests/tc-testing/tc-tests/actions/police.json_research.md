# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/police.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/police.json`
- Purpose: selftests for `police` action rate-limiter configuration, lifecycle operations, and control semantics.
- Important configuration: setup almost always flushes `action police`; verification uses text output from `ls`, `show`, or `get`. Some regexes intentionally accept multiple normalized burst renderings like `(1024Kb|1Mb)`.
- Coverage highlights: basic rate/burst/index creation, duplicate index rejection, optional `mtu`, `peakrate`, `overhead`, `linklayer`, `cookie`, max index, per-control action tests (`continue`, `drop`, `ok`=>`pass`, `reclassify`, `pipe`), `conform-exceed` textual and numeric forms, invalid rate/burst/peakrate/mtu parsing, replace rejection for `goto chain`, pps policing via `pkts_rate/pkts_burst`, invalid mixed bps+pps, and `skip_hw`.
- Dependencies/integration role: this file checks tc userspace normalization of policing parameters and action-state enumeration; it also documents default fields that appear even when not specified, such as default `mtu 2Kb` in many outputs.
- Risks: the suite is very printer-coupled, especially around unit normalization (`Kb`, `Mb`, `Mbit`) and default formatting; one invalid `goto chain` verify pattern expects index `0x5a` after creating index `90`, showing dependence on hexadecimal rendering knowledge.
- Study notes: visible contracts include `peakrate` requiring `mtu`, `goto chain` being invalid in this action context, and pps mode being mutually exclusive with traditional rate/burst mode.
